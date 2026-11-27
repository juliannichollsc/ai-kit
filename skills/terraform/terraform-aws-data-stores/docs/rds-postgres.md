# RDS PostgreSQL

## Full resource

```hcl
resource "aws_db_subnet_group" "orders" {
  name       = "orders-${terraform.workspace}"
  subnet_ids = var.database_subnet_ids
}

resource "aws_db_parameter_group" "orders" {
  name   = "orders-pg16-${terraform.workspace}"
  family = "postgres16"

  parameter {
    name  = "log_min_duration_statement"
    value = "500"                       # log queries slower than 500 ms
  }
  parameter {
    name  = "rds.force_ssl"
    value = "1"
  }

  lifecycle { create_before_destroy = true }
}

resource "aws_db_instance" "orders" {
  identifier     = "orders-${terraform.workspace}"
  engine         = "postgres"
  engine_version = "16"                 # major only; minors applied by AWS
  instance_class = var.db_instance_class

  db_name                     = "orders"
  username                    = "orders_admin"
  manage_master_user_password = true    # secret created + rotated by RDS

  allocated_storage     = 20
  max_allocated_storage = 100           # storage autoscaling ceiling
  storage_type          = "gp3"
  storage_encrypted     = true

  db_subnet_group_name   = aws_db_subnet_group.orders.name
  vpc_security_group_ids = [aws_security_group.db.id]
  publicly_accessible    = false
  parameter_group_name   = aws_db_parameter_group.orders.name

  multi_az                   = local.data_protection.multi_az
  backup_retention_period    = local.data_protection.backup_retention_period
  deletion_protection        = local.data_protection.deletion_protection
  skip_final_snapshot        = local.data_protection.skip_final_snapshot
  final_snapshot_identifier  = "orders-${terraform.workspace}-final"
  apply_immediately          = local.data_protection.apply_immediately
  auto_minor_version_upgrade = true
  copy_tags_to_snapshot      = true

  backup_window      = "03:00-04:00"
  maintenance_window = "sun:04:30-sun:05:30"

  performance_insights_enabled          = true
  performance_insights_retention_period = 7
  enabled_cloudwatch_logs_exports       = ["postgresql"]
}
```

## Version pinning

- Pin the **major** (`"16"`) and let `auto_minor_version_upgrade` apply patches in the
  maintenance window. Pinning a full minor (`"16.3"`) makes Terraform fight AWS when
  RDS auto-upgrades, producing a downgrade diff that fails.
- If you must pin a minor, add `lifecycle { ignore_changes = [engine_version] }` and
  upgrade deliberately.
- Major upgrades: set `allow_major_version_upgrade = true`, change `engine_version`
  and the parameter group `family` together, and run in a maintenance window after
  testing a snapshot restore.

## Master credentials

With `manage_master_user_password = true` the secret ARN is exposed as
`aws_db_instance.orders.master_user_secret[0].secret_arn`. It contains `username` and
`password` keys. Pass it to ECS:

```hcl
secrets = [
  { name = "DB_USER",     valueFrom = "${local.db_secret_arn}:username::" },
  { name = "DB_PASSWORD", valueFrom = "${local.db_secret_arn}:password::" },
]
```

Host, port and database name are not secret — pass them as plain environment variables
or SSM `String` parameters. Copying the master password into a second, hand-built
secret duplicates it and breaks automatic rotation.

Applications should connect with a least-privilege role created by a migration, not the
master user. The master user is for administration only.

## Access for humans

No public endpoint, no SSH. Operators use an SSM-managed bastion with port forwarding:

```bash
aws ssm start-session --target <bastion-instance-id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<db-endpoint>"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

The bastion's security group is just one entry in the DB ingress allowlist.

## Changes that replace the instance

Plan output `must be replaced` on a database means data loss without a snapshot. Common
triggers:

| Attribute | Notes |
|---|---|
| `identifier` | Rename = new instance |
| `storage_encrypted`, `kms_key_id` | Only via snapshot copy + restore |
| `db_subnet_group_name` (VPC change) | Requires restore or blue/green |
| `username` | Immutable |

Always read the plan for `aws_db_instance` replacements in CI and block them in prod
(policy check or required reviewer on the production environment).

## Blue/green and big changes

For engine upgrades or instance class changes on busy databases, use RDS Blue/Green
Deployments (`blue_green_update { enabled = true }`) to cut over in about a minute instead
of an in-place modify.

## Observability

- Export `postgresql` logs to CloudWatch with a retention period set on the log group.
- Alarm on `FreeStorageSpace`, `CPUUtilization`, `DatabaseConnections` and
  `ReplicaLag` (if read replicas exist).
- Performance Insights retention of 7 days is free; enable it everywhere.

## Anti-patterns

- `synchronize`/auto-migrate flags enabled in deployed environments; schema changes
  belong in versioned migrations run by the pipeline.
- One shared database instance for unrelated services with a shared master user.
- `allowed_cidr_blocks = [vpc_cidr]` instead of security group references.
- `backup_retention_period = 0` (disables automated backups and PITR).
