---
name: nestjs-opentelemetry
description: >
  Use when setting up, modifying, or debugging OpenTelemetry tracing and metrics in a NestJS service using OTLP exporters and auto-instrumentation.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS OpenTelemetry

## Why `bootstrapTelemetry()` Must Precede `NestFactory.create()`

The OTel Node SDK works by monkey-patching Node.js core modules (`http`, `net`, `dns`) and third-party libraries (`express`, `ioredis`, `pg`, `grpc-js`) at load time. `NestFactory.create()` imports and initialises these modules as part of loading `AppModule`. By the time `NestFactory.create()` returns, the modules are loaded and the patching window has closed.

Calling `bootstrapTelemetry()` after `NestFactory.create()` means the SDK patches modules that are already loaded — the monkey-patch targets are the wrong references. HTTP spans, database spans, and outbound call spans will not be created.

```typescript
// main.ts — module-scope, before bootstrap()
bootstrapTelemetry();

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  // ...
}
bootstrap();
```

`ConfigService` and NestJS DI are not available at this point. Read env vars directly from `process.env`. This is intentional — the SDK initialises before the DI container exists.

## OTLP/HTTP vs OTLP/gRPC

| | OTLP/HTTP (port 4318) | OTLP/gRPC (port 4317) |
|---|---|---|
| Proxy compatibility | Works through standard HTTP proxies | Requires HTTP/2 proxy support |
| Firewall rules | Port 4318 is often pre-allowed | Port 4317 may be blocked |
| Overhead | Slightly higher per-request overhead | Lower overhead, multiplexed |
| Header injection | Standard HTTP headers | gRPC metadata |

Default to OTLP/HTTP unless you have a specific reason for gRPC (high-volume service where per-request overhead matters, collector is co-located on the same node). HTTP is more portable and requires less infrastructure configuration.

Do not install both exporter packages. Having `exporter-trace-otlp-http` and `exporter-trace-otlp-grpc` in the same project causes confusion about which is active and doubles your dependency surface.

## Resource Attributes

```typescript
const resource = resourceFromAttributes({
  [ATTR_SERVICE_NAME]: process.env.SERVICE_NAME ?? 'my-service',
  [ATTR_SERVICE_VERSION]: process.env.SERVICE_VERSION ?? '0.0.0',
  [ATTR_DEPLOYMENT_ENVIRONMENT_NAME]: process.env.NODE_ENV ?? 'development',
});
```

Use constants from `@opentelemetry/semantic-conventions` (`ATTR_SERVICE_NAME`, `ATTR_SERVICE_VERSION`, `ATTR_DEPLOYMENT_ENVIRONMENT_NAME`). String literals like `'service.name'` work but break silently when the semantic conventions change between SDK versions.

`Resource.default()` provides the process and host attributes automatically (hostname, PID, runtime version). `resourceFromAttributes` merges with `Resource.default()` when passed to `NodeSDK` — you don't need to merge manually.

`service.name` is the single most important attribute. Without it, all traces appear under a generic name in your backend (Jaeger, Grafana Tempo, Honeycomb). `service.version` enables diff-ing traces between deployments. `deployment.environment` separates prod/staging/dev in backends that support environment filtering.

## `getNodeAutoInstrumentations()`: What It Instruments

`@opentelemetry/auto-instrumentations-node` covers: `http`/`https`, `express`, `fastify`, `@grpc/grpc-js`, `ioredis`, `redis`, `pg`, `mysql2`, `mongoose`, `dns`, `net`, `@nestjs/core` (via express instrumentation).

Disable selectively when an instrumentation causes overhead or noise:

```typescript
getNodeAutoInstrumentations({
  '@opentelemetry/instrumentation-dns': { enabled: false },
  '@opentelemetry/instrumentation-net': { enabled: false },
  '@opentelemetry/instrumentation-fs': { enabled: false },  // extremely noisy
})
```

`fs` instrumentation is disabled by default in recent versions but worth explicitly disabling — it instruments every file system read, producing thousands of spans per request in a typical NestJS app that loads config files.

## `PeriodicExportingMetricReader`: Interval

Default export interval is 60 seconds. The right value depends on your metrics backend's scrape interval and storage cost:

- 60s: appropriate for dashboards, SLO tracking
- 10-15s: appropriate when metrics drive alerting with low latency requirements
- >60s: reduces cardinality/cost but metrics lag behind reality

```typescript
new PeriodicExportingMetricReader({
  exporter: new OTLPMetricExporter({ url: `${endpoint}/v1/metrics` }),
  exportIntervalMillis: 60_000,
})
```

## Graceful Shutdown

```typescript
process.on('SIGTERM', () => {
  sdk.shutdown()
    .then(() => logger.log('OTel SDK shutdown complete'))
    .catch((err) => logger.error('OTel SDK shutdown error', err))
    .finally(() => process.exit(0));
});
```

Without `sdk.shutdown()`, spans and metrics that have been recorded but not yet exported are lost on process termination. With `dumb-init` forwarding `SIGTERM` to the Node process, this handler fires reliably. Without `dumb-init` (Node as PID 1), `SIGTERM` is ignored by default and this handler never runs.

`process.exit(0)` in `.finally` is required. After `sdk.shutdown()` resolves, the process has nothing keeping the event loop alive from the SDK side — but NestJS's own shutdown hooks and HTTP server may still be running. Calling `process.exit(0)` ensures the process terminates after telemetry is flushed.

## `OTEL_EXPORTER_OTLP_ENDPOINT` as Override

The OTel SDK reads `OTEL_EXPORTER_OTLP_ENDPOINT` automatically as a standard env var. If you configure the endpoint in code (`new OTLPTraceExporter({ url: ... })`), the SDK does NOT override it with the env var — the programmatic value takes precedence.

To support env-var-based override without code changes, read from `process.env` explicitly:

```typescript
const endpoint = process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'http://localhost:4318';
new OTLPTraceExporter({ url: `${endpoint}/v1/traces` })
```

This pattern lets you configure different collector endpoints per environment (local Jaeger, staging Grafana Agent, prod vendor) purely through env injection.

## Auto-Instrumentation vs Manual Spans

Auto-instrumentation: use for all infrastructure boundaries — inbound HTTP, outbound HTTP, database queries, Redis commands, gRPC calls, message queue interactions. These are already handled; adding manual spans here creates redundant, nested spans.

Manual spans: use for business logic boundaries that are invisible to auto-instrumentation — multi-step business transactions, queue message processing logic, batch job iterations, decision branches worth measuring:

```typescript
const tracer = trace.getTracer('my-service');
const span = tracer.startSpan('process-payment', {
  attributes: { 'payment.method': dto.method, 'payment.currency': dto.currency },
});
try {
  const result = await this.paymentGateway.charge(dto);
  span.setStatus({ code: SpanStatusCode.OK });
  return result;
} catch (err) {
  span.recordException(err);
  span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
  throw err;
} finally {
  span.end();
}
```

Use `SpanStatusCode.ERROR` + `recordException` on failure — this makes the span searchable by error in most backends and populates error attributes per semantic conventions. Never just `span.end()` on error without setting the status.
