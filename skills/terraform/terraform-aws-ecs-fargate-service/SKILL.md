---
name: terraform-aws-ecs-fargate-service
description: >
  Production pattern for containerized services on ECS Fargate with Terraform:
  ECR repository hygiene, task definitions with env vs secrets split, execution
  vs task roles, private networking, deployment circuit breaker, Cloud Map
  service discovery, API + worker pairs from one image, target-tracking
  autoscaling, and the CI/Terraform ownership boundary for image tags. Use when
  adding or reviewing an ECS service, task definition, ECR repo, or autoscaling.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# ECS Fargate Service

Assumes `terraform-aws-foundations` (env map, default tags, naming) and a VPC from
`terraform-aws-networking` (private subnets, VPC endpoints for ECR/Logs/Secrets Manager).

## Reference docs

| Topic | Read |
|---|---|
| Container definition, env vs secrets, roles, logs, health check | `docs/task-definition.md` |
| CPU and SQS-backlog target tracking, min/max per environment | `docs/autoscaling.md` |

## 1. ECR repository

```hcl
resource "aws_ecr_repository" "orders" {
  name                 = "orders-${terraform.workspace}"
  image_tag_mutability = "IMMUTABLE"          # a tag always means the same bytes
  image_scanning_configuration { scan_on_push = true }
  encryption_configuration { encryption_type = "KMS" }
}

resource "aws_ecr_lifecycle_policy" "orders" {
  repository = aws_ecr_repository.orders.name
  policy = jsonencode({ rules = [
    { rulePriority = 1, description = "drop untagged after 7d",
      selection = { tagStatus = "untagged", countType = "sinceImagePushed", countUnit = "days", countNumber = 7 },
      action = { type = "expire" } },
    { rulePriority = 2, description = "keep last 30 images",
      selection = { tagStatus = "any", countType = "imageCountMoreThan", countNumber = 30 },
      action = { type = "expire" } },
  ] })
}

resource "aws_ssm_parameter" "orders_ecr_url" {      # CI reads this, never hard-codes it
  name  = "/orders/${terraform.workspace}/ecr-url"
  type  = "String"
  value = aws_ecr_repository.orders.repository_url
}
```

`IMMUTABLE` makes `:latest` impossible to overwrite, which is the point: deploys reference a
commit SHA (or digest), so rollbacks are "deploy the previous SHA", not "hope the tag is right".

## 2. Who owns the image tag?

Two valid models — pick one per service and document it in the stack README.

| Model | How | Tradeoff |
|---|---|---|
| **Terraform owns** | `var.image_tag` passed by CI (`-var image_tag=$GITHUB_SHA`) | Single source of truth; every deploy is a `terraform apply` |
| **CI owns** | Terraform creates the first revision; CI registers new revisions (`aws ecs register-task-definition` / `amazon-ecs-deploy-task-definition`); service has `lifecycle { ignore_changes = [task_definition] }` | Fast app deploys; Terraform no longer sees env-var drift made by CI |

Never use `:latest` with either model — ECS will not redeploy on a tag that did not change,
and a restarted task may silently pull a different build.

## 3. Service

```hcl
resource "aws_ecs_service" "orders_api" {
  name            = "orders-api"
  cluster         = var.cluster_arn
  task_definition = aws_ecs_task_definition.orders_api.arn
  desired_count   = local.env.is_prod ? 2 : 1
  launch_type     = "FARGATE"
  enable_execute_command = !local.env.is_prod   # ECS Exec for debugging outside prod

  network_configuration {
    subnets          = var.private_subnet_ids
    security_groups  = [aws_security_group.orders_api.id]
    assign_public_ip = false                    # egress via NAT or VPC endpoints
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true                             # failed deploy returns to last steady state
  }
  deployment_minimum_healthy_percent = 100
  deployment_maximum_percent         = 200

  service_registries { registry_arn = aws_service_discovery_service.orders_api.arn }

  dynamic "load_balancer" {                     # only when exposed through an NLB/ALB
    for_each = var.target_group_arn == null ? [] : [1]
    content {
      target_group_arn = var.target_group_arn
      container_name   = "orders-api"
      container_port   = local.app_port
    }
  }

  lifecycle { ignore_changes = [desired_count] } # autoscaling owns it after creation
}
```

Security groups: allow ingress **from other security groups** (load balancer, caller
services), not from the whole VPC CIDR. Database/cache SGs allow this service's SG id.

## 4. Service discovery (east-west)

```hcl
resource "aws_service_discovery_service" "orders_api" {
  name = "orders-api"
  dns_config {
    namespace_id   = var.cloudmap_namespace_id      # private DNS namespace, e.g. "internal.local"
    routing_policy = "MULTIVALUE"
    dns_records { type = "A", ttl = 10 }
  }
  health_check_custom_config { failure_threshold = 1 }
}

locals {
  app_port      = 3000
  internal_urls = {                                  # one place builds every internal URL
    for svc in ["orders-api", "billing-api", "documents-api"] :
    svc => "http://${svc}.${var.cloudmap_namespace_name}:${local.app_port}"
  }
}
# environment: { name = "BILLING_API_URL", value = local.internal_urls["billing-api"] }
```

Hand-written strings like `"http://billing-api-service.cluster-${terraform.workspace}:3000"`
copied into many files drift the moment a service is renamed. Derive them once.

## 5. API + worker from one image

Same ECR image, same secrets, different `command` and no load balancer for the worker.
Factor the shared parts into locals (or a small internal module) so the two task
definitions cannot diverge on env vars:

```hcl
locals {
  orders_common_env     = [{ name = "NODE_ENV", value = terraform.workspace }, /* ... */]
  orders_common_secrets = [/* see docs/task-definition.md */]
}
# api:    command = ["node", "dist/main.js"]
# worker: command = ["node", "dist/worker.js"]   + SQS-backlog autoscaling
```

## Anti-patterns

- Plain-text passwords, SMTP credentials or API keys in `environment` — use `secrets`.
- `desired_count` managed by both Terraform and autoscaling (missing `ignore_changes`).
- Large blocks of commented-out scaling resources — delete them; Git keeps history.
- One security group rule "all ports from VPC CIDR" shared by every service.
- Copy-pasting a 200-line service file per microservice: extract a module with
  `name`, `image`, `command`, `env`, `secrets`, `cpu`, `memory`, `autoscaling` inputs.

## Checklist

- [ ] ECR: immutable tags, scan on push, lifecycle policy, URL in SSM
- [ ] Image referenced by SHA/digest; ownership model (Terraform vs CI) documented
- [ ] Secrets only through `secrets`; execution role scoped to those ARNs
- [ ] Private subnets, `assign_public_ip = false`, SG-to-SG rules
- [ ] Circuit breaker with rollback enabled
- [ ] Internal URLs derived from Cloud Map names in one local
- [ ] Autoscaling with target tracking; `ignore_changes = [desired_count]`
