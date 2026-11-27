---
name: python-lambda-service-architecture
description: >
  Production structure for Python 3.12 AWS Lambda functions that talk to
  PostgreSQL: thin handler + services layer, module-scope clients reused across
  warm invocations, SSM parameter indirection with a cached resolver, a
  Lambda-tuned SQLAlchemy engine, per-item savepoints, structured JSON logging,
  and correct return-vs-raise semantics per trigger (SQS, schedule, API). Use
  when creating or reviewing a Python Lambda, its lambda_function.py, util.py,
  models.py or local runner.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Python Lambda — Service Architecture

A Lambda is a long-lived process that happens to receive events. Design for the
**warm container** (reuse) and the **failure semantics of its trigger** (retries).

## Reference docs

| Topic | Read |
|---|---|
| Engine tuning, session per invocation, savepoints, partial batch failures | `docs/database-sessions.md` |
| SSM resolver with batching/TTL, JSON logger, local runner | `docs/logging-and-config.md` |

## 1. Layout

```
src/orders-ingest/
  lambda_function.py   # handler: parse event, route, open session, map errors. Nothing else.
  models.py            # SQLAlchemy models + engine/session factory
  util.py              # config resolver (SSM cache)
  run_local.py         # local runner: injects config, replays events/*.json
  config/
    logger_setup.py    # JSON logger
    enums.py           # StrEnum statuses / codes
    mappings.py        # external field -> column mapping
  helpers/             # pure functions: converters, decimal utils (unit-tested)
  services/            # one module per entity/concern; all business logic here
  requirements.txt     # runtime deps only
```

Rules:

- The handler **orchestrates**; services **decide**. If the handler has an `if`
  about business state, move it to a service.
- `helpers/` are pure (no I/O) — the cheapest code to test.
- Each Lambda ships its own `requirements.txt`. Test tooling lives in a root
  `requirements-dev.txt`, never in the deployed artifact.

## 2. Module scope vs invocation scope

```python
# module scope: created once per container, reused while warm
s3 = boto3.client("s3")
engine = build_engine()            # see docs/database-sessions.md

def lambda_handler(event, context):
    # invocation scope: anything that must not leak between events
    reset_request_caches()
    correlation_id = context.aws_request_id
    ...
```

- Clients, engine, compiled regexes, static config: **module scope**.
- Per-event memo caches (entity lookups, tokens with short expiry): reset at the
  start of every invocation, otherwise event N sees data cached by event N-1.
- Never mutate module globals from business code; pass state explicitly.

## 3. Configuration through SSM indirection

The template passes the **parameter path**, not the value:

```yaml
Environment:
  Variables:
    DB_HOST_SSM: /orders/prod/db/host
    DB_PASSWORD_SSM: /orders/prod/db/password
```

The code resolves `*_SSM` env vars through a cached resolver. Values never appear
in the function configuration, the console, or CloudFormation outputs. A new
secret = create the parameter + add the env var + grant `ssm:GetParameters` on
that path (and `kms:Decrypt` for SecureString with a customer key).

Common mistakes in hand-rolled resolvers: one `GetParameter` call per value
(cold-start latency), no TTL (rotated passwords never picked up until the
container dies), and `return None` on failure (the error surfaces later as a
confusing `NoneType` crash). Resolve in batches, cache with TTL, **raise**.

## 4. Database work

- Engine at module scope, tuned for one concurrent request per container.
- One `Session` per invocation, closed in `finally`.
- Each independent item (SQS record, inbox row, file entry) runs in its own
  `session.begin_nested()` savepoint: a poison item rolls back alone.
- **Never** call `Base.metadata.create_all()` or seed reference data inside the
  handler. It adds latency to every cold start, races between concurrent
  containers and hides missing migrations. Schema changes go through migrations
  (Alembic) at deploy time; seeds are idempotent upserts run by a deploy step.

## 5. Return vs raise — per trigger

| Trigger | Signal failure by | Why |
|---|---|---|
| SQS (event source mapping) | `{"batchItemFailures": [{"itemIdentifier": msg_id}]}` with `ReportBatchItemFailures` enabled | Only failed messages are retried / sent to the DLQ |
| EventBridge schedule / async invoke | **raise** | A returned dict is "success": no retry, no error metric, no alarm |
| API Gateway proxy | return `{"statusCode": ...}` | Client error 4xx vs server 5xx; never leak stack traces |
| Direct invoke (ops/manual) | raise or return a summary | Caller reads the payload |

A frequent bug: an SQS handler that catches everything and returns
`{"statusCode": 500}`. Lambda treats that as success, deletes the whole batch
and the failure is lost. Status codes mean nothing outside API Gateway.

## 6. Trigger routing

When one function serves several triggers, route on the **event shape** first:

```python
def lambda_handler(event, context):
    if "Records" in event and event["Records"][0].get("eventSource") == "aws:sqs":
        return handle_sqs(event, context)
    if event.get("task") == "inbox-sweep":          # schedule Input payload
        return handle_sweep(event, context)
    raise ValueError(f"Unsupported event: keys={sorted(event)[:5]}")
```

Prefer **one function per trigger** when the code paths share little — separate
timeouts, memory, concurrency limits and alarms are worth more than one fewer
resource.

Unwrap envelopes explicitly: an S3 notification delivered through SNS → SQS
arrives as `body` (SNS JSON) → `Message` (S3 JSON) → `Records` unless the
subscription uses raw message delivery.

## 7. Timeouts and limits

- Function timeout < SQS visibility timeout (AWS requires visibility ≥ timeout;
  use 6× for retries headroom).
- Cap work per invocation (batch size, `LIMIT` on claims) so one run finishes
  well inside the timeout; leftovers are picked up by the next run.
- Set HTTP client timeouts on every outbound call (connect + read). A hung call
  burns the whole Lambda timeout.

## Checklist

- [ ] Handler only parses, routes, opens/closes the session and maps errors
- [ ] Clients and engine at module scope; per-request caches reset per invocation
- [ ] Config via `*_SSM` paths; resolver batches, caches with TTL and raises
- [ ] No `create_all` / seeding in the handler; migrations at deploy
- [ ] Savepoint per independent item; session closed in `finally`
- [ ] SQS uses `batchItemFailures`; schedules raise; APIs return 4xx/5xx correctly
- [ ] JSON logs with `correlation_id`; no `print()`
- [ ] Outbound HTTP calls have explicit timeouts
- [ ] `run_local.py` runs the real handler with injected config
