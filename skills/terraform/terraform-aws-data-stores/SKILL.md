---
name: terraform-aws-data-stores
description: >
  Provision stateful AWS data stores safely with Terraform: RDS PostgreSQL,
  ElastiCache Valkey/Redis, DynamoDB tables and S3 data buckets, with
  environment-driven protection toggles, encryption, network isolation and
  credentials owned by Secrets Manager. Use when adding or reviewing a database,
  cache, table or file bucket, or when hardening data stores before production.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Data Stores — RDS, Cache, DynamoDB, S3

Builds on `terraform-aws-foundations` (`local.env`, `local.is_prod`) and
`terraform-aws-networking` (database subnets, security groups). Data stores are the
one place where a careless `apply` destroys business data — protection is not optional.

## Reference docs

| Topic | Read |
|---|---|
| RDS PostgreSQL: full resource, parameter group, upgrades, access | `docs/rds-postgres.md` |
| ElastiCache Valkey/Redis and DynamoDB | `docs/cache-and-dynamodb.md` |

## 1. Protection toggles come from the environment

```hcl
locals {
  data_protection = {
    deletion_protection     = local.is_prod
    skip_final_snapshot     = !local.is_prod
    backup_retention_period = local.is_prod ? 14 : 1
    multi_az                = local.is_prod
    apply_immediately       = !local.is_prod   # prod changes wait for the maintenance window
  }
}
```

Hard-coding `deletion_protection = false`, `skip_final_snapshot = true` and
`backup_retention_period = 1` "for now" is how those values reach production. Derive
them from one flag so promoting a stack to prod flips them all at once.

For stores that must never be destroyed by Terraform, add
`lifecycle { prevent_destroy = true }` in prod-only stacks.

## 2. Network isolation

- Place databases and caches in **database subnets** with no route to the internet.
- Allow ingress by **source security group ID**, not by VPC CIDR. A CIDR rule admits
  every workload in the VPC; an SG rule admits only the services you listed.
- Keep the allowlist as a variable/list built from service module outputs; the bastion
  (SSM-managed, see `terraform-aws-networking`) is just another entry.

```hcl
resource "aws_vpc_security_group_ingress_rule" "db_from_services" {
  for_each                     = toset(var.db_client_security_group_ids)
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = each.value
  ip_protocol                  = "tcp"
  from_port                    = 5432
  to_port                      = 5432
}
```

## 3. Credentials are never Terraform inputs

| Store | Credential source |
|---|---|
| RDS | `manage_master_user_password = true` — RDS creates and rotates the secret |
| ElastiCache | `random_password` → Secrets Manager → task definition `secrets` |
| DynamoDB / S3 | IAM role of the consumer; no credentials |

The master password never appears in variables, outputs or plain environment variables.
Applications receive it through ECS `secrets` (see `terraform-aws-ecs-fargate-service`
and `terraform-aws-secrets-management`). Note that `random_password.result` is still
stored in state — protect the state bucket accordingly.

## 4. Encryption everywhere

- RDS: `storage_encrypted = true` (cannot be enabled later without a snapshot restore).
- ElastiCache: `at_rest_encryption_enabled` and `transit_encryption_enabled`.
- DynamoDB: SSE is always on; choose a customer-managed KMS key for regulated data.
- S3: default SSE plus Block Public Access.

## 5. S3 data buckets

```hcl
resource "aws_s3_bucket" "files" {
  bucket = "acme-orders-files-${terraform.workspace}"
}

resource "aws_s3_bucket_public_access_block" "files" {
  bucket                  = aws_s3_bucket.files.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "files" {
  bucket = aws_s3_bucket.files.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_lifecycle_configuration" "files" {
  bucket = aws_s3_bucket.files.id

  rule {
    id     = "expire-tmp"
    status = "Enabled"
    filter { prefix = "tmp/" }
    expiration { days = 7 }
  }

  rule {
    id     = "abort-multipart"
    status = "Enabled"
    filter {}
    abort_incomplete_multipart_upload { days_after_initiation = 3 }
  }

  rule {
    id     = "expire-noncurrent"
    status = "Enabled"
    filter {}
    noncurrent_version_expiration { noncurrent_days = 30 }
  }
}

resource "aws_ssm_parameter" "files_bucket" {
  name  = "/orders/${terraform.workspace}/files-bucket"
  type  = "String"
  value = aws_s3_bucket.files.bucket
}
```

Design key prefixes around lifecycle: generated/temporary objects under `tmp/` or
`generated/`, permanent ones under a separate prefix. Lifecycle filters work on prefix
and tags, so a flat namespace cannot be cleaned up selectively.

Publish names/endpoints to SSM so applications and other stacks resolve them at runtime
instead of reading Terraform state.

## 6. Sizing defaults per environment

| Store | Non-prod | Prod starting point |
|---|---|---|
| RDS PostgreSQL | `db.t4g.micro`, single-AZ | `db.t4g.medium`+, Multi-AZ, 14-day backups |
| Valkey/Redis | 1 node `cache.t4g.micro` | 2+ nodes, automatic failover, Multi-AZ |
| DynamoDB | on-demand | on-demand until traffic is predictable, then provisioned + autoscaling |

Prefer Graviton (`t4g`, `m7g`, `r7g`) classes; they are cheaper for the same capacity.

## Checklist

- [ ] Protection flags derived from `local.is_prod`, not literals
- [ ] Database/cache in database subnets; ingress by source SG IDs only
- [ ] RDS `manage_master_user_password = true`; no passwords in variables/outputs
- [ ] Encryption at rest (and in transit for cache) enabled at creation
- [ ] DynamoDB PITR + `deletion_protection_enabled` in prod
- [ ] S3: BPA, versioning, lifecycle by prefix, abort incomplete multipart uploads
- [ ] Endpoints/names published to SSM for consumers
