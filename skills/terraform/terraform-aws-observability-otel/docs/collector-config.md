# Collector Config + ECS Wiring

## `otel/managed.yaml`

Forwards to a managed OTLP backend. Every variable comes from the container environment or
ECS secrets — the file is identical across environments.

```yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }
  prometheus:                       # collector self-metrics
    config:
      scrape_configs:
        - job_name: otel-collector
          scrape_interval: 30s
          static_configs: [{ targets: ["localhost:8888"] }]

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 20
  resource:
    attributes:
      - { key: deployment.environment.name, value: "${env:DEPLOY_ENV}", action: upsert }
  batch:
    timeout: 2s
    send_batch_size: 1024
    send_batch_max_size: 2048

extensions:
  health_check: { endpoint: 0.0.0.0:13133 }
  basicauth/backend:
    client_auth:
      username: ${env:BACKEND_USER}
      password: ${env:BACKEND_TOKEN}

exporters:
  otlphttp/backend:
    endpoint: ${env:BACKEND_OTLP_ENDPOINT}
    auth: { authenticator: basicauth/backend }
    compression: gzip
    retry_on_failure: { enabled: true, initial_interval: 1s, max_interval: 30s, max_elapsed_time: 300s }
    sending_queue: { enabled: true, num_consumers: 4, queue_size: 5000 }

service:
  extensions: [health_check, basicauth/backend]
  telemetry:
    logs: { level: info }
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [otlphttp/backend]
    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, resource, batch]
      exporters: [otlphttp/backend]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [otlphttp/backend]
```

## `otel/selfhosted.yaml` (differences only)

```yaml
exporters:
  otlp/selfhosted:
    endpoint: ${env:BACKEND_OTLP_ENDPOINT}   # e.g. otel-backend.dev.internal:4317 (private DNS)
    tls: { insecure: true }                  # acceptable only inside the VPC; prefer TLS
  debug: { verbosity: basic }                # dev convenience
# pipelines export to [otlp/selfhosted, debug]; no basicauth extension
```

Some vendors want separate exporters per signal (Prometheus remote-write for metrics, OTLP for
traces and logs). Keep one extension per credential set, and still feed all of them from env.

## Terraform: task definition

```hcl
resource "aws_ecs_task_definition" "otel_collector" {
  family                   = "otel-collector-${terraform.workspace}"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 512
  memory                   = 1024
  execution_role_arn       = aws_iam_role.otel_execution.arn   # can read otel secret only

  container_definitions = jsonencode([{
    name      = "otel-collector"
    image     = "otel/opentelemetry-collector-contrib:${var.otel_collector_version}"
    essential = true
    command   = ["--config=env:OTEL_CONFIG"]
    portMappings = [for p in [4317, 4318, 13133] : { containerPort = p, protocol = "tcp" }]

    environment = [
      { name = "OTEL_CONFIG", value = local.otel_config },             # file(), no secrets inside
      { name = "DEPLOY_ENV", value = terraform.workspace },
      { name = "BACKEND_OTLP_ENDPOINT", value = local.otel_backend_endpoint },
    ]
    secrets = local.otel_backend == "managed" ? [
      for k in ["BACKEND_USER", "BACKEND_TOKEN"] : {
        name      = k
        valueFrom = "${aws_secretsmanager_secret.otel_backend.arn}:${k}::"
      }
    ] : []

    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = aws_cloudwatch_log_group.otel_collector.name
        awslogs-region        = var.aws_region
        awslogs-stream-prefix = "otel"
      }
    }
  }])
}

variable "otel_collector_version" {
  description = "Pinned collector-contrib version; upgrade deliberately."
  type        = string
  default     = "0.135.0"
}
```

The secret itself is created empty by Terraform and populated out of band (console, CLI, or a
CI job with `TF_VAR_`-free tooling) — see `terraform-aws-secrets-management`.

## Validating a config before deploy

```bash
docker run --rm -v "$PWD/otel:/cfg" \
  -e DEPLOY_ENV=dev -e BACKEND_OTLP_ENDPOINT=http://localhost:4318 \
  -e BACKEND_USER=x -e BACKEND_TOKEN=y \
  otel/opentelemetry-collector-contrib:0.135.0 validate --config=/cfg/managed.yaml
```

Add this as a CI step for PRs touching `otel/` (`terraform-ci-github-actions`).

## Application side (Node example)

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector.internal.local:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_SERVICE_NAME=orders-api
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.2
```

Initialize the SDK before the framework loads (`node --require ./otel.js dist/main.js`) or
auto-instrumentation of HTTP/DB clients misses the first imports.
