# Stack Layout — From One Root Module to Many Stacks

## The monolith problem

A single root module that holds networking, every service, every database, DNS,
certificates and CI roles works until roughly 30–40 files. After that:

- **Blast radius.** A typo in a frontend bucket blocks the plan for the VPC.
- **Plan time.** Every plan refreshes hundreds of resources; CI takes minutes.
- **Locking.** One state lock means one team applies at a time.
- **Review noise.** A one-line change produces a plan nobody reads in full.

Signs it is time to split: plans take > 3 minutes, unrelated changes block
each other, or you are tempted to use `-target` in CI.

## Target layout

```
infrastructure/
  modules/                    # or a separate versioned repo
    ecs-service/
    static-site/
  stacks/
    00-bootstrap/             # state bucket, OIDC provider, CI roles (applied rarely, by admins)
    10-network/               # VPC, subnets, endpoints, private DNS, bastion
    20-shared/                # ECS cluster, ACM certs, budgets
    30-data-orders/           # RDS / cache / buckets owned by one domain
    40-svc-orders/            # ECR, task defs, services, API Gateway for that domain
    40-svc-billing/
    50-web-portal/            # S3 + CloudFront frontends
    60-observability/         # collector, dashboards, alarms
```

Numeric prefixes encode apply order. Stacks at the same number are independent
and can be applied in parallel by CI (see `terraform-ci-github-actions`).

### Granularity rule of thumb

Split by **owner and change frequency**, not by AWS service:

| Changes | Stack |
|---|---|
| Yearly, by platform team | network, bootstrap |
| Monthly, shared | cluster, certificates |
| Weekly, by one squad | that squad's data + services |
| Daily, by CI | nothing — image tags are deployed by the app pipeline, not Terraform |

Keep data (RDS, buckets) in a separate stack from the services that use them.
Services are recreated freely; data stacks get `prevent_destroy` and slower review.

## Cross-stack contracts

A downstream stack needs upstream IDs (VPC ID, subnet IDs, cluster ARN).
Three options, best first.

### 1. SSM parameters as the published interface (recommended)

Upstream writes:

```hcl
resource "aws_ssm_parameter" "private_subnet_ids" {
  name  = "/platform/${terraform.workspace}/network/private-subnet-ids"
  type  = "StringList"
  value = join(",", module.vpc.private_subnet_ids)
}
```

Downstream reads:

```hcl
data "aws_ssm_parameter" "private_subnet_ids" {
  name = "/platform/${terraform.workspace}/network/private-subnet-ids"
}

locals {
  private_subnet_ids = split(",", data.aws_ssm_parameter.private_subnet_ids.value)
}
```

Why: the consumer needs only `ssm:GetParameter` on a path, not read access to
the whole upstream state (which contains secrets). Applications and CI can read
the same parameters (bucket names, ECR URLs, queue URLs) — one source of truth.

### 2. Data sources by tag or name

```hcl
data "aws_vpc" "main" {
  tags = { Name = "platform-${terraform.workspace}" }
}
```

Fine for a few well-known resources. Fragile if names change.

### 3. `terraform_remote_state`

Couples the consumer to the upstream backend layout and grants full state read.
Use only inside a single team's boundary.

## Shared values without copy-paste

Domain names, CIDRs and account IDs are needed by many stacks. Put them in a
tiny "config" module that only outputs values:

```hcl
module "config" {
  source = "../../modules/config"   # outputs env map, domains, base tags
}

locals {
  env = module.config.environments[terraform.workspace]
}
```

Never duplicate the env map in each stack by hand — drift between copies is
the most common source of "works in staging, broken in prod".

## Migrating state out of the monolith

1. Create the new stack with the same resource code.
2. Move state, not infrastructure. New stack:
   ```hcl
   import {
     to = aws_ecr_repository.orders
     id = "orders-${terraform.workspace}"
   }
   ```
   Old stack:
   ```hcl
   removed {
     from = aws_ecr_repository.orders
     lifecycle { destroy = false }
   }
   ```
3. Plan both stacks: the new one must show **import, 0 to add/destroy**; the old
   one must show **0 to destroy** (the resource is only forgotten).
4. Apply the new stack first, then the old one.
5. Repeat stack by stack. Never move data stores and their consumers in the same PR.

## Modules

- A module earns its place when it is used **3+ times** or hides real complexity
  (a static site = bucket + OAC + policy + distribution + DNS).
- Thin wrappers over a single resource add indirection and nothing else.
- Version modules with tags (`v1.4.2`) and a CHANGELOG. Consumers upgrade
  deliberately with `terraform init -upgrade` and a reviewed plan.
- Inputs: required first, sensible defaults, `validation` blocks for anything
  with a format (CIDR, ARN, name length).
- Outputs: IDs, ARNs, names and the security group ID — whatever consumers
  need to wire IAM and networking without reaching inside the module.
