---
name: nestjs-async-local-storage
description: >
  Use when propagating request-scoped context (trace IDs, user identity, audit data) through
  the async call chain in NestJS without passing parameters — middleware setup, provider patterns,
  logger integration, gRPC services, TypeORM Subscribers, and critical gotchas.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS AsyncLocalStorage — Context Propagation

`AsyncLocalStorage` (ALS) from Node.js `async_hooks` provides a store that survives across
`await` boundaries and Observable pipelines within a single async call chain. Every piece of
code that runs inside `als.run(store, fn)` — no matter how many `await` hops or RxJS operators
intervene — can call `als.getStore()` and receive the same object.

## The problem ALS solves

In a layered NestJS application a single HTTP request touches middleware, guards, interceptors,
services, repositories, and loggers. Adding a `traceId` parameter to every function in that
chain is brittle and couples unrelated layers. ALS lets you write the context once at the
entry point and read it anywhere downstream, with no parameter threading.

## When to use ALS vs passing parameters

| Situation | Approach |
|---|---|
| Call site controls the function signature | Pass as a parameter — explicit, easy to test |
| Logger / subscriber / helper with no parameter channel | ALS — read the store inside the method body |
| gRPC service receiving a call (no HTTP Request object) | ALS populated by an interceptor |
| TypeORM Subscriber running on entity events | ALS module-level singleton imported directly |
| Scheduled job that defines its own context boundary | `als.enterWith(ctx)` at job start |

Prefer explicit parameters whenever feasible. ALS introduces hidden coupling that makes unit
tests harder: you must arrange the store before calling the code under test.

## The three canonical use cases

### 1. Trace context (W3C traceparent / x-trace-id)

A `NestMiddleware` parses the incoming `traceparent` header, generates fallback IDs, and calls
`traceStorage.run(ctx, () => next())` so every downstream layer — services, repositories,
logger — can read `{ traceId, spanId }` without receiving them as parameters.

See [trace-context-middleware.md](./docs/trace-context-middleware.md).

### 2. Audit userId (interceptor + TypeORM Subscriber)

An interceptor extracts the authenticated `userId` from the JWT/metadata and calls
`auditContextService.runWithUserId(userId, () => next.handle())`. TypeORM Subscribers read the
userId to stamp `createdBy` / `updatedBy` on every entity write — without any parameter change
to repository call sites.

See [injectable-provider-pattern.md](./docs/injectable-provider-pattern.md).

### 3. Logger enrichment (structured log fields)

A custom `LoggerService` reads `traceId` and `spanId` from the store inside each log method so
every log entry is automatically correlated to the request — no manual field passing required.

Covered in both [trace-context-middleware.md](./docs/trace-context-middleware.md) (pattern) and
[als-gotchas.md](./docs/als-gotchas.md) (constructor trap).

## Two structural patterns

**Module-level singleton** — instantiate `new AsyncLocalStorage()` at module scope and
`export` the reference. Use when only the middleware writes and everything else reads via
the imported reference. No DI token required.

**Injectable provider** — register the ALS instance as `useValue` under a string token and
wrap it in a service. Use when multiple services need to read or write through NestJS DI.
Mark the module `@Global()` and import it once in `AppModule`.

## Internal docs index

| File | What it covers |
|---|---|
| [trace-context-middleware.md](./docs/trace-context-middleware.md) | Full middleware implementation, W3C traceparent parsing, AppModule wiring, logger integration |
| [injectable-provider-pattern.md](./docs/injectable-provider-pattern.md) | ALS as a DI provider, `AuditContextService`, interceptor usage, `@Global()` module |
| [als-gotchas.md](./docs/als-gotchas.md) | Critical failure modes, setTimeout propagation, worker_threads, nested run(), TypeORM Subscribers, checklist |
