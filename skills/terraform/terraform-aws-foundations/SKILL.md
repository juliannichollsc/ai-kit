---
name: terraform-aws-foundations
description: >
  Baseline for any Terraform-on-AWS repository: version pinning, S3 remote state
  with native locking, workspace-per-environment configuration maps, account
  guards, default tags, naming, and module sourcing. Use when bootstrapping a new
  Terraform repo, adding a new environment, reviewing versions.tf/backend.tf/
  variables.tf, or splitting a monolithic root module into stacks.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Terraform on AWS — Foundations

Every other `terraform-aws-*` skill in this library assumes the conventions below.
Get these right first; they are expensive to change once state exists.

## Reference docs

| Topic | Read |
|---|---|
| Splitting one big root module into stacks, cross-stack contracts | `docs/stack-layout.md` |
| Workspaces vs directories, env maps, account guards, domains per env | `docs/environments-and-accounts.md` |

## 1. Pin everything

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"
  required_providers {
    aws    = { source = "hashicorp/aws", version = "~> 5.80" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}
```

- `~> 5.80` allows minor/patch upgrades, blocks the next major. Never leave a provider unpinned.
- **Commit `.terraform.lock.hcl`.** It records provider checksums; ignoring it makes CI and laptops resolve different builds. Regenerate for all CI platforms with `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`.
- Pin module sources to a tag: `?ref=v1.4.2`. A `?ref=main` source means a merge in the module repo silently changes the next plan of every consumer.

## 2. Remote state with native S3 locking

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-terraform-state"   # one bucket per account or org
    key          = "platform/networking.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true                     # Terraform >= 1.10, no DynamoDB table needed
  }
}
```

- The state bucket is created **outside** this config (bootstrap stack or console) with versioning, SSE-KMS, and Block Public Access on. Versioning is your undo button for a corrupted state.
- One `key` per stack. Workspaces automatically prefix the key with `env:/<workspace>/`.
- Backend blocks cannot use variables. For per-env buckets, use partial configuration: `terraform init -backend-config=backend/prod.hcl`.

## 3. Provider: account guard + default tags

```hcl
provider "aws" {
  region              = var.aws_region
  allowed_account_ids = [local.env.account_id]   # plan fails in the wrong account

  default_tags {
    tags = {
      Environment = terraform.workspace
      ManagedBy   = "terraform"
      Repository  = "acme/infrastructure"
    }
  }
}

provider "aws" {                 # CloudFront/ACM-for-CloudFront live in us-east-1
  alias               = "us_east_1"
  region              = "us-east-1"
  allowed_account_ids = [local.env.account_id]
  default_tags { tags = { Environment = terraform.workspace, ManagedBy = "terraform" } }
}
```

`allowed_account_ids` replaces hand-rolled tricks such as `tobool("ERROR...")` inside a local. It fails before any API call and prints both account IDs.

`default_tags` removes the need to `merge(var.tags, {...})` on every resource. Keep resource-level `tags` only for what differs (`Name`, `Project`, `Owner`). Enforce required keys with TFLint's `aws_resource_missing_tags` (see `terraform-ci-github-actions`).

## 4. One environment map, looked up once

```hcl
variable "environments" {
  description = "Per-workspace settings. Keys must match workspace names."
  type = map(object({
    account_id  = string
    vpc_cidr    = string
    az_count    = number
    is_prod     = bool
  }))
}

locals {
  env         = var.environments[terraform.workspace]
  name_suffix = terraform.workspace
  is_prod     = local.env.is_prod
}
```

Reference `local.env.*` everywhere — never `var.environments[terraform.workspace].x` repeated across files. Drive behavior from **flags in the map** (`is_prod`, `enable_qa_host`) rather than `terraform.workspace == "production"` string comparisons scattered through the code.

## 5. Naming

| Item | Convention | Example |
|---|---|---|
| Terraform identifiers | `snake_case` | `module.orders_api_service` |
| AWS resource names | `<project>-<component>-<env>` | `orders-api-staging` |
| SSM parameter paths | `/<project>/<env>/<key>` | `/orders/staging/db-host` |
| Secrets Manager | `<project>/<env>/<purpose>` | `orders/staging/app` |
| Log groups | `/ecs/<project>-<component>-<env>` | `/ecs/orders-api-staging` |

Include the environment in every globally-unique name (S3 buckets, IAM roles, ALBs) even with one account per environment — it makes cross-account mistakes visible in the console. Avoid spaces and leading characters in file names (`" adapter.tf"` is legal and invisible in most listings).

## 6. File layout inside a stack

```
stacks/orders/
  versions.tf     terraform{} + providers
  backend.tf      backend "s3"
  variables.tf    inputs with description + type (+ validation)
  locals.tf       env lookup, names, computed values
  main.tf         or split by concern: ecr.tf, ecs.tf, rds.tf, dns.tf
  outputs.tf      every output has a description
```

Every variable and output gets a `description` and an explicit `type`. TFLint's `terraform_documented_variables`, `terraform_typed_variables`, `terraform_unused_declarations` enforce this.

## 7. Refactor without destroying

Renaming a resource or moving it into a module is a destroy/create unless you tell Terraform:

```hcl
moved {
  from = aws_instance.jump
  to   = module.bastion.aws_instance.this
}
```

Use `removed { from = ... lifecycle { destroy = false } }` to drop something from state without deleting it, and `import {}` blocks (reviewed in a plan) instead of ad-hoc `terraform import`.

## Checklist

- [ ] `required_version` and every provider pinned; `.terraform.lock.hcl` committed
- [ ] Module sources pinned to tags, not branches
- [ ] Backend encrypted, versioned bucket, `use_lockfile = true`
- [ ] `allowed_account_ids` set on every provider block
- [ ] `default_tags` set; required tags enforced by TFLint
- [ ] Single `local.env` lookup; behavior driven by flags, not workspace string compares
- [ ] No secrets in `variables.tf` defaults or committed `*.tfvars` (see `terraform-aws-secrets-management`)
- [ ] Renames use `moved` blocks
