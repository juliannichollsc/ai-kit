---
name: terraform-aws-observability-otel
description: >
  Run an OpenTelemetry Collector as a shared ECS Fargate service with Terraform:
  config delivered through an environment variable, backend selection per
  environment (managed SaaS vs self-hosted), credentials injected as ECS secrets
  instead of rendered into the config, pipeline ordering, health checks, sampling,
  and how applications discover the collector. Use when adding tracing/metrics/
  logs export, editing an otel-config.yml, or standing up a self-hosted backend.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# OpenTelemetry Collector on ECS

Apps export OTLP to **one** in-VPC collector; the collector batches, enriches, and forwards to
the backend. Switching vendors, or using a self-hosted backend in dev and a SaaS in prod,
becomes a collector config change — no app redeploy.

```
orders-api ─┐                       ┌─► managed backend (traces/metrics/logs)
orders-wkr ─┼─ OTLP 4317/4318 ─► otel-collector (ECS) ─┤
billing-api ┘   (Cloud Map DNS)     └─► self-hosted backend (private DNS)
```

## Reference docs

| Topic | Read |
|---|---|
| Full collector YAML, Terraform task definition with secrets | `docs/collector-config.md` |
| Self-hosted backend on EC2: EBS, user_data, ALB/TLS, DNS | `docs/self-hosted-backend-ec2.md` |

## 1. Config through an env var, chosen per environment

The collector accepts `--config=env:OTEL_CONFIG`, so no image rebuild or EFS mount is needed.

```hcl
locals {
  otel_backend = local.env.is_prod ? "managed" : "selfhosted"   # flag in the env map is better
  otel_config  = file("${path.module}/otel/${local.otel_backend}.yaml")
}
# container: command = ["--config=env:OTEL_CONFIG"], environment OTEL_CONFIG = local.otel_config
```

Use `file()`, not `templatefile()`. The YAML references everything variable through the
collector's own expansion — `${env:BACKEND_ENDPOINT}` — so there is nothing for Terraform to
substitute. If you do need `templatefile`, every collector reference must be escaped as
`$${env:VAR}`, which is easy to get wrong.

## 2. Never render credentials into the config

Anti-pattern: read backend usernames/passwords from SSM in Terraform, substitute them into the
YAML with `templatestring`, and pass the result as `OTEL_CONFIG`. The rendered config —
passwords included — is now stored in plain text in the task definition (visible to anyone with
`ecs:DescribeTaskDefinition`), in Terraform state, and in plan output.

Instead:

```yaml
exporters:
  otlphttp/backend:
    endpoint: ${env:BACKEND_OTLP_ENDPOINT}
    auth: { authenticator: basicauth/backend }
extensions:
  basicauth/backend:
    client_auth:
      username: ${env:BACKEND_USER}
      password: ${env:BACKEND_TOKEN}
```

and supply `BACKEND_USER` / `BACKEND_TOKEN` through the container `secrets` block
(Secrets Manager JSON keys — see `terraform-aws-secrets-management`). The task definition then
holds only ARNs.

## 3. Pipeline rules

- `memory_limiter` **first** in every pipeline — it must refuse data before anything buffers it.
  Use `limit_percentage: 80` / `spike_limit_percentage: 20` so it tracks the task size.
- `batch` **last** before exporters.
- A `resource` processor upserts `deployment.environment.name` (older backends expect
  `deployment.environment`) so every signal is filterable by env, even from apps that forgot it.
- `debug` exporter with `verbosity: detailed` only in dev — in prod it doubles log ingestion cost.
- Exporters get `retry_on_failure` and `sending_queue` so a backend blip does not drop data.

## 4. Sampling

Start with **head sampling in the SDK** (`OTEL_TRACES_SAMPLER=parentbased_traceidratio`,
`OTEL_TRACES_SAMPLER_ARG=0.2`): cheapest, no collector state. A `probabilistic_sampler` at
`100` is a no-op — remove it or set a real value. Tail sampling (keep all errors, sample
successes) requires every span of a trace to reach the same collector instance: fine with
`desired_count = 1`, needs a `loadbalancing` exporter tier beyond that.

## 5. Service and discovery

- Pin the image: `otel/opentelemetry-collector-contrib:<x.y.z>`. A floating tag changes
  component behavior under you; upgrade deliberately and read the changelog.
- Ports: `4317` OTLP gRPC, `4318` OTLP HTTP, `13133` health_check extension. Security group:
  ingress only from application security groups, never `0.0.0.0/0`.
- Register in Cloud Map (`terraform-aws-ecs-fargate-service`) and give apps one local:

```hcl
locals {
  otel_endpoint_http = "http://otel-collector.${var.cloudmap_namespace_name}:4318"
}
# app environment:
#   OTEL_EXPORTER_OTLP_ENDPOINT = local.otel_endpoint_http
#   OTEL_EXPORTER_OTLP_PROTOCOL = "http/protobuf"
#   OTEL_SERVICE_NAME           = "orders-api"
#   OTEL_RESOURCE_ATTRIBUTES    = "deployment.environment.name=${terraform.workspace}"
```

- Health: the contrib image is distroless (no shell, no `wget`), so an ECS `CMD-SHELL`
  health check cannot run in it. Either build a thin image that adds a static health-probe
  binary, or rely on the `health_check` extension through an NLB target group / alarm on the
  collector's own `otelcol_exporter_send_failed_*` metrics.
- Size: 0.5 vCPU / 1 GB handles a modest fleet; scale on CPU like any service. Run 2 tasks in
  production so a deploy does not create a telemetry gap.

## Checklist

- [ ] Collector image pinned; config loaded with `file()` and `${env:...}` references
- [ ] No credentials in `environment` or in the rendered config; only in `secrets`
- [ ] `memory_limiter` first, `batch` last, `resource` sets the environment attribute
- [ ] `debug` exporter disabled outside dev; exporters have retry + queue
- [ ] Sampling decided explicitly (SDK head sampling or tail with routing)
- [ ] Apps get the endpoint from one Cloud Map–based local
- [ ] Ingress restricted to application security groups
