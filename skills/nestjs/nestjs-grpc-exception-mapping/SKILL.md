---
name: nestjs-grpc-exception-mapping
description: >
  Use when building gRPC-to-HTTP exception filters in NestJS, mapping RpcException or raw @grpc/grpc-js errors to HTTP status codes, chaining multiple exception filters, or translating validation errors with i18n in a microservices gateway.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS gRPC Exception Mapping

## The Problem

When an HTTP gateway calls a gRPC microservice, two distinct error shapes can arrive at an exception filter:

1. **Raw `@grpc/grpc-js` error** — thrown by the native gRPC channel, never wrapped by NestJS. Carries a numeric `code` from the `Status` enum and a `details` string.
2. **`RpcException`** — explicitly thrown in the microservice with `throw new RpcException(...)`. Payload is retrieved via `.getError()`, returning `{ code: string; message: string }` where `code` is a custom domain string.

If your filter handles only one of these shapes, the other arrives unhandled and the client receives a silent 500. This is the single most common mistake when adding gRPC microservices behind an HTTP gateway.

## Why a Separate Filter per Type

NestJS exception filters are statically typed via their `@Catch(...)` decorator. A filter decorated with `@Catch(RpcException)` only intercepts instances of that class — raw gRPC errors are plain JavaScript objects and bypass it entirely.

The correct approach is to use `@Catch()` with no arguments on the gRPC filter so it intercepts every thrown value, inspect the shape at runtime, and re-throw anything it does not recognise. A second catch-all filter (`AllExceptionsFilter`) sits outside it in the chain and catches everything re-thrown, including i18n validation errors and unexpected exceptions.

This two-filter design keeps concerns separated:

- `GrpcExceptionFilter` — translates gRPC error shapes to `HttpException`
- `AllExceptionsFilter` — translates i18n validation errors and formats all remaining exceptions

## Why Filter Registration Order Matters

NestJS applies `APP_FILTER` providers in **reverse registration order** at the global scope — last registered captures first. Register `GrpcExceptionFilter` first and `AllExceptionsFilter` last so the catch-all is the outermost layer:

```typescript
providers: [
  { provide: APP_FILTER, useClass: GrpcExceptionFilter },  // inner
  { provide: APP_FILTER, useClass: AllExceptionsFilter },  // outer
],
```

The chain only works correctly when the inner filter re-throws for shapes it does not own. If it swallows an unknown exception instead, the outer filter never sees it and the client receives an empty 200.

## Internal Documents

| Document | Covers |
|---|---|
| [`docs/grpc-to-http-status-codes.md`](./docs/grpc-to-http-status-codes.md) | Runtime detection of both error shapes, the full 13-entry `GRPC_TO_HTTP` status map, `mapErrorCodeToException` for domain string codes, and the complete `GrpcExceptionFilter` implementation. |
| [`docs/filter-chain-i18n.md`](./docs/filter-chain-i18n.md) | Filter registration order, `AllExceptionsFilter` with i18n support, constraint message format convention, `useFactory` injection for `I18nService`, and the anti-patterns that break the chain silently. |

Read `docs/grpc-to-http-status-codes.md` first when implementing the filter from scratch. Read `docs/filter-chain-i18n.md` when wiring filters into `AppModule` or adding i18n validation translation.
