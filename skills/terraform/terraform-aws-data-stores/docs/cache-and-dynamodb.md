# ElastiCache (Valkey/Redis) and DynamoDB

## Valkey replication group

Valkey is the open-source fork of Redis supported by ElastiCache, protocol-compatible
with Redis clients and cheaper than the Redis engine. Use it for new caches.

```hcl
resource "random_password" "cache_auth" {
  length  = 32
  special = false          # ElastiCache AUTH tokens allow only printable chars minus some symbols
}

resource "aws_secretsmanager_secret" "cache" {
  name                    = "orders/${terraform.workspace}/cache"
  recovery_window_in_days = local.is_prod ? 30 : 0
}

resource "aws_secretsmanager_secret_version" "cache" {
  secret_id = aws_secretsmanager_secret.cache.id
  secret_string = jsonencode({
    REDIS_PASSWORD = random_password.cache_auth.result
  })
}

resource "aws_elasticache_subnet_group" "cache" {
  name       = "orders-cache-${terraform.workspace}"
  subnet_ids = var.database_subnet_ids
}

resource "aws_elasticache_replication_group" "cache" {
  replication_group_id = "orders-cache-${terraform.workspace}"
  description          = "Orders cache"
  engine               = "valkey"
  engine_version       = "8.0"
  node_type            = var.cache_node_type
  port                 = 6379

  num_cache_clusters         = local.is_prod ? 2 : 1
  automatic_failover_enabled = local.is_prod
  multi_az_enabled           = local.is_prod

  subnet_group_name  = aws_elasticache_subnet_group.cache.name
  security_group_ids = [aws_security_group.cache.id]

  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token                 = random_password.cache_auth.result
  auth_token_update_strategy = "ROTATE"

  snapshot_retention_limit = local.is_prod ? 3 : 0
  apply_immediately        = !local.is_prod
}
```

Notes:

- `automatic_failover_enabled` and `multi_az_enabled` require at least 2 nodes.
- With `transit_encryption_enabled`, clients must use TLS (`rediss://`). Most "cannot
  connect" issues after enabling encryption are clients still using plain TCP.
- Expose `primary_endpoint_address` for writes and `reader_endpoint_address` for reads.
- The cache is not a source of truth. Size it so that a full flush degrades latency but
  not correctness.
- Prefer ElastiCache Serverless for spiky or unknown workloads; you trade per-node
  control for zero capacity planning.

## DynamoDB table

```hcl
resource "aws_dynamodb_table" "permissions" {
  name         = "orders-permissions-${terraform.workspace}"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "pk"
  range_key    = "sk"

  attribute {
    name = "pk"
    type = "S"
  }
  attribute {
    name = "sk"
    type = "S"
  }
  attribute {
    name = "gsi1pk"
    type = "S"
  }

  global_secondary_index {
    name            = "gsi1"
    hash_key        = "gsi1pk"
    range_key       = "sk"
    projection_type = "ALL"
  }

  ttl {
    attribute_name = "expires_at"     # epoch seconds; expired items deleted for free
    enabled        = true
  }

  point_in_time_recovery { enabled = true }

  server_side_encryption {
    enabled = true                    # omit kms_key_arn for the AWS-managed key
  }

  deletion_protection_enabled = local.is_prod
}
```

Rules:

- Declare `attribute` blocks **only** for keys used by the table or its indexes.
  Declaring non-key attributes fails validation.
- Generic `pk`/`sk` names support single-table design; table-per-entity is fine for
  small services but makes cross-entity queries expensive later.
- PITR costs little and is the only way to recover from a bad batch write; enable it in
  every environment that holds data you care about.
- TTL deletion is eventually consistent (can lag by hours). Filter expired items in
  queries if exactness matters.
- Start on-demand. Switch to provisioned capacity with autoscaling only once traffic is
  stable and cost justifies it.

## Access from services

Neither DynamoDB nor S3 needs credentials. Grant the consuming task role a scoped policy:

```hcl
data "aws_iam_policy_document" "permissions_table" {
  statement {
    actions = [
      "dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:UpdateItem",
      "dynamodb:DeleteItem", "dynamodb:Query",
    ]
    resources = [
      aws_dynamodb_table.permissions.arn,
      "${aws_dynamodb_table.permissions.arn}/index/*",
    ]
  }
}
```

Avoid `dynamodb:*` on `*`. `Scan` is rarely needed by an online service; leave it out
unless a use case requires it.

Reach DynamoDB through a VPC gateway endpoint (free) from private subnets — see
`terraform-aws-networking`.

## Monitoring

| Store | Alarm on |
|---|---|
| Valkey/Redis | `EngineCPUUtilization`, `DatabaseMemoryUsagePercentage`, `Evictions`, `CurrConnections` |
| DynamoDB | `ThrottledRequests`, `SystemErrors`, `UserErrors` spikes |
