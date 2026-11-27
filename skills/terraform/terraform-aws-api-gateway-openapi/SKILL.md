---
name: terraform-aws-api-gateway-openapi
description: >
  API Gateway REST APIs defined from an OpenAPI document with Terraform: private
  integration over VPC Link to an NLB, CORS via mock OPTIONS and gateway
  responses, deployments that redeploy on body change, stages with access logs
  and throttling, custom domains (REGIONAL vs EDGE), and generating the spec from
  the application so it never drifts. Use when exposing an internal ECS service
  publicly, editing an *-api.yaml schema, or debugging CORS/redeploy issues.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# API Gateway REST from OpenAPI

Topology: client → API Gateway (public, TLS, throttling, CORS) → VPC Link → internal NLB →
ECS service in private subnets (see `terraform-aws-ecs-fargate-service`). The container never
gets a public IP and the NLB is `internal = true`.

## Reference docs

| Topic | Read |
|---|---|
| Template variables, `x-amazon-apigateway-integration`, escaping, generation script | `docs/openapi-template.md` |
| Preflight OPTIONS, gateway responses, credentials, allowed origins | `docs/cors-and-gateway-responses.md` |

## 1. VPC Link + REST API from the spec

```hcl
resource "aws_api_gateway_vpc_link" "orders" {
  name        = "orders-${terraform.workspace}"
  target_arns = [aws_lb.orders_internal_nlb.arn]       # REST VPC links target NLBs only
}

locals {
  orders_api_body = templatefile("${path.module}/openapi/orders-api.yaml", {
    api_title    = "orders-api-${terraform.workspace}"
    backend_host = aws_lb.orders_internal_nlb.dns_name
    backend_port = 3000
    vpc_link_id  = aws_api_gateway_vpc_link.orders.id
    cors_origin  = "https://app.${local.base_domain}"
  })
}

resource "aws_api_gateway_rest_api" "orders" {
  name               = "orders-api-${terraform.workspace}"
  body               = local.orders_api_body
  binary_media_types = ["multipart/form-data", "application/pdf", "image/*"]
  endpoint_configuration { types = ["REGIONAL"] }
}
```

`binary_media_types` is required for file uploads/downloads; without it API Gateway
treats bodies as UTF-8 text and corrupts them.

## 2. Deployment that follows the body

```hcl
resource "aws_api_gateway_deployment" "orders" {
  rest_api_id = aws_api_gateway_rest_api.orders.id
  triggers    = { redeployment = sha256(local.orders_api_body) }
  lifecycle { create_before_destroy = true }
}
```

Without `triggers`, editing the spec updates the API definition but the stage keeps serving
the old deployment — the classic "I changed the route and nothing happened". Without
`create_before_destroy`, Terraform tries to delete the deployment the stage still points to.

## 3. Stage: access logs + throttling

```hcl
resource "aws_cloudwatch_log_group" "orders_api_access" {
  name              = "/aws/api-gateway/orders-api-${terraform.workspace}"
  retention_in_days = local.env.is_prod ? 30 : 7
}

resource "aws_api_gateway_stage" "orders" {
  rest_api_id   = aws_api_gateway_rest_api.orders.id
  deployment_id = aws_api_gateway_deployment.orders.id
  stage_name    = terraform.workspace
  access_log_settings {
    destination_arn = aws_cloudwatch_log_group.orders_api_access.arn
    format = jsonencode({
      requestId = "$context.requestId", ip = "$context.identity.sourceIp",
      method = "$context.httpMethod", path = "$context.resourcePath",
      status = "$context.status", latency = "$context.responseLatency",
      integrationStatus = "$context.integration.status",
      integrationError  = "$context.integration.error"
    })
  }
}

resource "aws_api_gateway_method_settings" "orders_all" {
  rest_api_id = aws_api_gateway_rest_api.orders.id
  stage_name  = aws_api_gateway_stage.orders.stage_name
  method_path = "*/*"
  settings {
    throttling_rate_limit  = 100
    throttling_burst_limit = 200
    metrics_enabled        = true
    logging_level          = local.env.is_prod ? "ERROR" : "INFO"
    data_trace_enabled     = false     # would log full request/response bodies
  }
}
```

Access logging and execution logging require the per-region account setting
(`aws_api_gateway_account` with a CloudWatch role). Create it **once per account/region**
in a shared stack — every service stack managing it causes flapping.

## 4. Custom domain

| Endpoint | Certificate | Region of cert | DNS alias target |
|---|---|---|---|
| `REGIONAL` | `regional_certificate_arn` | same as API | `regional_domain_name` / `regional_zone_id` |
| `EDGE` | `certificate_arn` | **us-east-1** | `cloudfront_domain_name` / `cloudfront_zone_id` |

```hcl
resource "aws_api_gateway_domain_name" "orders" {
  domain_name              = "api.orders.${local.base_domain}"
  regional_certificate_arn = var.regional_certificate_arn
  security_policy          = "TLS_1_2"
  endpoint_configuration { types = ["REGIONAL"] }
}

resource "aws_api_gateway_base_path_mapping" "orders" {
  api_id      = aws_api_gateway_rest_api.orders.id
  stage_name  = aws_api_gateway_stage.orders.stage_name
  domain_name = aws_api_gateway_domain_name.orders.domain_name
}

resource "aws_route53_record" "orders_api" {
  zone_id = var.public_zone_id
  name    = aws_api_gateway_domain_name.orders.domain_name
  type    = "A"
  alias {
    name                   = aws_api_gateway_domain_name.orders.regional_domain_name
    zone_id                = aws_api_gateway_domain_name.orders.regional_zone_id
    evaluate_target_health = false
  }
}
```

Mixing them up (EDGE domain with a regional cert, or alias to the wrong attribute) fails at
apply or resolves to nothing. Certificates: see `terraform-aws-static-site-cloudfront`.

## 5. Keep the spec generated, not hand-edited

Hand-maintained OpenAPI files grow to thousands of lines and drift from the code. Instead:

1. The app exports its spec at build time (e.g. NestJS `SwaggerModule.createDocument` → JSON).
2. A script injects `x-amazon-apigateway-integration` + OPTIONS per path (see docs).
3. CI commits or uploads the result; Terraform only does `templatefile` substitution.

Review the generated diff in the PR — a removed path in the app becomes a removed route.

## Anti-patterns

- `Access-Control-Allow-Origin: '*'` together with `Allow-Credentials: true` (browsers reject it).
- One shared spec file copied between APIs and edited by hand in both.
- Hard-coded backend URLs or VPC link IDs inside the YAML instead of template variables.
- No throttling: one misbehaving client exhausts the account-level limit for every API.

## Checklist

- [ ] Internal NLB + VPC Link; containers not public
- [ ] Deployment `triggers` on `sha256(body)` and `create_before_destroy`
- [ ] Access logs JSON with retention; throttling set; `data_trace_enabled = false`
- [ ] Domain type matches certificate region and alias attributes
- [ ] CORS origin injected per environment; gateway responses carry CORS headers
- [ ] Spec generated from the app, integration blocks injected by script
