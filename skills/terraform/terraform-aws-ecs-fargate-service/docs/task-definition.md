# Task Definition — env vs secrets, roles, logs

## Two roles, two purposes

| Role | Used by | Needs |
|---|---|---|
| **Execution role** | ECS agent, before the container starts | Pull from ECR, write to CloudWatch Logs, read the specific secrets referenced in `secrets` |
| **Task role** | Your application code at runtime | Whatever the app calls: S3 bucket, SQS queue, SES, EventBridge bus |

Mixing them (one role with everything) means the agent can do what the app can and vice versa.
Never attach `AdministratorAccess` or `*:*` to either.

```hcl
data "aws_iam_policy_document" "ecs_tasks_trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals { type = "Service", identifiers = ["ecs-tasks.amazonaws.com"] }
  }
}

resource "aws_iam_role" "orders_execution" {
  name               = "orders-execution-${terraform.workspace}"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_trust.json
}

resource "aws_iam_role_policy_attachment" "orders_execution_managed" {
  role       = aws_iam_role.orders_execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_iam_role_policy" "orders_execution_secrets" {
  role = aws_iam_role.orders_execution.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["secretsmanager:GetSecretValue"]
      Resource = [aws_secretsmanager_secret.orders_app.arn]
    }]
  })
}

resource "aws_iam_role" "orders_task" {
  name               = "orders-task-${terraform.workspace}"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_trust.json
}
# attach least-privilege app policies to orders_task (S3 prefix, SQS queue ARN, ...)
```

## Log group

Create it in Terraform so retention is explicit (the default is "never expire"):

```hcl
resource "aws_cloudwatch_log_group" "orders_api" {
  name              = "/ecs/orders-api-${terraform.workspace}"
  retention_in_days = local.env.is_prod ? 30 : 7
}
```

## Task definition

```hcl
resource "aws_ecs_task_definition" "orders_api" {
  family                   = "orders-api-${terraform.workspace}"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.orders_execution.arn
  task_role_arn            = aws_iam_role.orders_task.arn
  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = "ARM64"            # cheaper; build images for arm64
  }

  container_definitions = jsonencode([{
    name      = "orders-api"
    image     = "${aws_ecr_repository.orders.repository_url}:${var.image_tag}"
    essential = true
    command   = ["node", "dist/main.js"]
    portMappings = [{ containerPort = local.app_port, protocol = "tcp" }]

    environment = [                                # non-sensitive configuration only
      { name = "NODE_ENV", value = terraform.workspace },
      { name = "PORT", value = tostring(local.app_port) },
      { name = "AWS_REGION", value = var.aws_region },
      { name = "BILLING_API_URL", value = local.internal_urls["billing-api"] },
    ]

    secrets = [                                    # resolved by the execution role at start
      for key in ["DB_HOST", "DB_USER", "DB_PASSWORD", "DB_NAME"] : {
        name      = key
        valueFrom = "${aws_secretsmanager_secret.orders_app.arn}:${key}::"
      }
    ]

    healthCheck = {
      command     = ["CMD-SHELL", "wget -qO- http://localhost:${local.app_port}/health || exit 1"]
      interval    = 30
      timeout     = 5
      retries     = 3
      startPeriod = 30
    }

    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = aws_cloudwatch_log_group.orders_api.name
        awslogs-region        = var.aws_region
        awslogs-stream-prefix = "orders-api"
      }
    }
  }])
}
```

### `valueFrom` syntax

`<secret-arn>:<json-key>:<version-stage>:<version-id>` — trailing `::` means "current version".
One JSON secret with many keys is cheaper and easier to rotate than one secret per value.
For SSM parameters, `valueFrom` is the parameter ARN (or name in the same region).

### What goes where

| Value | `environment` | `secrets` |
|---|---|---|
| Ports, region, feature flags, internal URLs, queue URLs | yes | |
| DB host/user/password, API keys, SMTP credentials, signing keys | | yes |
| Third-party base URLs | yes (unless they embed tokens) | |

Changing a secret value does **not** restart tasks. Force a new deployment
(`aws ecs update-service --force-new-deployment`) after rotation, or have the app read
Secrets Manager at runtime with caching.

## Sizing

Valid Fargate pairs: 256 CPU → 512–2048 MB, 512 → 1–4 GB, 1024 → 2–8 GB. Start small,
watch `MemoryUtilization` in Container Insights, then adjust. Enable Container Insights
in production clusters; it is cheap relative to debugging blind.
