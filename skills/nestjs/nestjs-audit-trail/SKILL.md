---
name: nestjs-audit-trail
description: >
  Use when implementing audit trail in NestJS: @Auditable class decorator with Reflect.metadata, AuditContextService backed by AsyncLocalStorage, HTTP and gRPC interceptors that inject userId into the context, and TypeORM subscribers that persist AuditLog records on insert/update/remove.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <entity-or-module>
---

# NestJS Audit Trail — AsyncLocalStorage + Decorators + Subscribers

## The problem

In a multi-layer NestJS application — HTTP controllers, gRPC handlers, TypeORM subscribers, background jobs — you need to know *who* performed an action when persisting an audit record. The naive solution is passing `userId` as a parameter through every service method and repository call. This pollutes signatures, couples unrelated layers, and breaks down entirely inside TypeORM lifecycle hooks, which are called by the ORM with no awareness of the originating request.

The audit trail pattern solves this by storing `userId` once per request in an `AsyncLocalStorage` context and reading it from anywhere in the call tree — including TypeORM subscribers — without changing any function signatures.

## Core components

### `AuditContextService`

Wraps a private `AsyncLocalStorage<{ userId: string }>` instance. Exposes two methods only:

- `runWithUserId(userId, fn)` — opens an async context, runs `fn` inside it, returns whatever `fn` returns. Interceptors call this wrapping `next.handle()`.
- `getUserId()` — reads the current store. Always returns `'system'` as default, never `null` in the stored value — the subscriber must always have a valid string to persist.

The service is marked `@Global()` inside `AuditModule` and imported once in `AppModule`. All consumers receive it via normal NestJS DI.

### `@Auditable` decorator

A class decorator applied to `@Entity()` classes. Stores `AuditableOptions` (including an `exclude` list of sensitive column names) as `Reflect` metadata on the entity constructor. The TypeORM subscriber reads this metadata to decide whether — and how — to log a given mutation.

See [`docs/auditable-decorator.md`](./docs/auditable-decorator.md) for the full implementation and rationale.

### HTTP and gRPC interceptors

Two `APP_INTERCEPTOR` providers, registered in `AppModule`, that extract `userId` from the inbound request and call `runWithUserId` around `next.handle()`. The gRPC interceptor reads `user-id` from gRPC `Metadata`; the HTTP interceptor resolves from `req.user`, Bearer token, or cookie, with a gRPC auth stub for token verification. Both fall back to `'system'` and never block the request.

See [`docs/audit-interceptors.md`](./docs/audit-interceptors.md) for the full implementation and rationale.

### TypeORM subscriber

An `@Injectable()` class implementing `EntitySubscriberInterface` that pushes itself onto `dataSource.subscribers` in the constructor (avoiding the static-scan limitation of `@EventSubscriber()`). Handles `afterInsert`, `afterUpdate`, and `afterRemove`. For each event it checks `getAuditableOptions` on the entity constructor, builds a column diff for updates using `event.updatedColumns`, and fire-and-forgets a `saveLog` call so the original transaction is never affected.

See [`docs/typeorm-subscriber.md`](./docs/typeorm-subscriber.md) for the full implementation and rationale.

## Internal docs index

| File | Covers |
|---|---|
| [`docs/auditable-decorator.md`](./docs/auditable-decorator.md) | `@Auditable` decorator, `AUDITABLE_METADATA_KEY` Symbol, `AuditableOptions`, `getAuditableOptions` helper, where to apply, how the subscriber accesses metadata |
| [`docs/audit-interceptors.md`](./docs/audit-interceptors.md) | `AuditGrpcInterceptor`, `AuditHttpInterceptor`, fallback chain, `runWithUserId` + Observable scope, `OnModuleInit` gRPC stub, `APP_INTERCEPTOR` registration |
| [`docs/typeorm-subscriber.md`](./docs/typeorm-subscriber.md) | Subscriber DI registration, `afterInsert`/`afterUpdate`/`afterRemove` hooks, `updatedColumns` diff, `void` fire-and-forget, `AuditLog` entity shape |

## Quick constraints

- `AsyncLocalStorage` is never exposed outside `AuditContextService`.
- `'system'` is the always-valid fallback `userId`; interceptors never pass `null` to `runWithUserId` when a stored audit log is expected.
- `@Auditable` is applied to `@Entity()` classes only — never to modules or controllers.
- Sensitive columns (`passwordHash`, `refreshToken`, `secretKey`) are excluded via `AuditableOptions.exclude` at decoration time, not filtered after the fact.
- Subscriber hooks are synchronous from TypeORM's perspective; async work is fire-and-forget with internal try/catch — the original transaction must not be affected.
