# Environments and Accounts

## One AWS account per environment

Run `development`, `staging` and `production` in **separate AWS accounts**
under AWS Organizations. Accounts are the only hard blast-radius boundary in
AWS: IAM mistakes, quota exhaustion and runaway costs stay contained.

A dedicated account (often "shared" or "dns") owns the public Route53 zones;
environment accounts get records created through a provider alias with a
cross-account role (see below).

## Workspaces vs directories

| Approach | Use when | Watch out for |
|---|---|---|
| **Workspaces** (`terraform workspace select staging`) | Environments are structurally identical; differences fit in a config map | Easy to apply in the wrong workspace → mitigate with `allowed_account_ids` |
| **Directory per env** (`envs/staging/main.tf` calling modules) | Environments differ structurally (prod has extra regions, DR) | Duplication between env folders; keep them thin |

Workspaces + one account per env + `allowed_account_ids` is a solid default for
small and medium platforms. The CI pipeline (not humans) selects the workspace
from the branch (see `terraform-ci-github-actions`).

## The environment map

```hcl
variable "environments" {
  description = "Per-workspace settings. Keys must match workspace names."
  type = map(object({
    account_id     = string
    vpc_cidr       = string
    az_count       = number
    is_prod        = bool
    enable_qa_host = optional(bool, false)
    alert_emails   = optional(list(string), [])
  }))

  validation {
    condition     = alltrue([for k, v in var.environments : can(cidrhost(v.vpc_cidr, 0))])
    error_message = "Every vpc_cidr must be a valid CIDR block."
  }
}
```

Values live in `environments.auto.tfvars` (committed — no secrets in it):

```hcl
environments = {
  development = { account_id = "111111111111", vpc_cidr = "10.30.0.0/16", az_count = 2, is_prod = false, enable_qa_host = true }
  staging     = { account_id = "222222222222", vpc_cidr = "10.20.0.0/16", az_count = 2, is_prod = false }
  production  = { account_id = "333333333333", vpc_cidr = "10.10.0.0/16", az_count = 3, is_prod = true }
}
```

Rules:

- **Non-overlapping CIDRs** across environments, even in separate accounts —
  you will want VPC peering, Transit Gateway or a VPN eventually.
- Subnet CIDRs are **computed**, not listed by hand:
  `cidrsubnet(local.env.vpc_cidr, 8, index)`. Hand-written lists drift and collide.
- Anything that varies per env (sizes, counts, toggles) goes in the map.
  Anything sensitive (phone numbers, emails of people, credentials) does **not** —
  feed those from CI secrets or SSM (see `terraform-aws-secrets-management`).
- `optional()` with defaults keeps entries short and lets you add fields without
  touching every environment.

### Guard against an unknown workspace

A missing key gives a cryptic "Invalid index" error. Make it explicit:

```hcl
resource "terraform_data" "workspace_guard" {
  lifecycle {
    precondition {
      condition     = contains(keys(var.environments), terraform.workspace)
      error_message = "Workspace '${terraform.workspace}' is not defined in var.environments."
    }
  }
}
```

The `default` workspace should never be applied; this guard blocks it.

## Prod vs non-prod toggles

Derive safety settings from a single flag instead of repeating conditionals:

```hcl
locals {
  is_prod = local.env.is_prod

  protection = {
    deletion_protection     = local.is_prod
    skip_final_snapshot     = !local.is_prod
    backup_retention_days   = local.is_prod ? 14 : 1
    log_retention_days      = local.is_prod ? 90 : 14
    secret_recovery_days    = local.is_prod ? 30 : 0
  }
}
```

Every data-store and logging resource then reads `local.protection.*`. A reviewer
can audit the prod/non-prod difference in one block.

## Domains per environment

Production uses the apex; other environments get a prefix:

```hcl
locals {
  domain_prefix = local.is_prod ? "" : "${terraform.workspace}."
  base_domain   = "${local.domain_prefix}${var.root_domain}"   # staging.example.com
  api_domain    = "api.${local.base_domain}"                   # api.staging.example.com
}
```

Use a variable for `root_domain`. Hosted zone IDs are looked up, not hard-coded:

```hcl
data "aws_route53_zone" "root" {
  provider = aws.dns
  name     = var.root_domain
}
```

## Cross-account DNS provider

```hcl
provider "aws" {
  alias  = "dns"
  region = var.aws_region
  assume_role {
    role_arn = "arn:aws:iam::${var.dns_account_id}:role/route53-record-manager"
  }
}
```

The role in the DNS account allows only `route53:ChangeResourceRecordSets`,
`route53:GetChange` and `route53:List*/Get*` on the specific zone ARNs. Records
(ACM validation, SES DKIM, aliases) use `provider = aws.dns`.

If CI lacks permission on a zone, do not fall back to "create the record by
hand and note it in a comment". Either grant the scoped role or gate the record
behind a documented boolean variable that defaults to `true`.

## Budget per account

Every environment account gets an `aws_budgets_budget` with forecasted and
actual alerts. Subscriber addresses come from a variable or a distribution list
held in CI secrets — never personal addresses committed to the repo.
