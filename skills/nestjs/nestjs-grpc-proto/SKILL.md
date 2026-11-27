---
name: nestjs-grpc-proto
description: >
  Use when registering gRPC clients in NestJS with ClientsModule, writing GrpcOptions factories, wiring ReflectionService, or calling gRPC methods as Promises from services.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS gRPC + Proto Client Wiring

## `ClientsModule.register` vs `registerAsync`

Never use `ClientsModule.register` in production. It forces hardcoded URLs and credentials at module definition time. `registerAsync` defers to the DI container, so `ConfigService` is available and credentials come from env.

`registerAsync` takes the standard `useFactory` / `inject` / `imports` shape. Centralise all client registrations in a dedicated `GrpcClientsModule` and re-export the result — feature modules import `GrpcClientsModule`, not individual clients.

## `GrpcOptions` Factory: Required vs Optional Fields

Mandatory: `transport: Transport.GRPC`, `options.package`, `options.protoPath`, `options.url`.

Optional but relevant:
- `options.loader` — controls proto loader behaviour (e.g. `keepCase`, `longs`, `enums`). Default is usually fine; override only when proto field names collide with JS reserved words or you need `longs: String`.
- `options.channelOptions` — pass `{ 'grpc.keepalive_time_ms': 10000 }` for long-lived connections.
- `options.credentials` — defaults to insecure. For mTLS pass `grpc.credentials.createSsl(...)`.

`options.url` must be a `host:port` string, no protocol prefix. `'my-service:50051'` is correct; `'grpc://my-service:50051'` breaks the channel.

## `ReflectionService` in `onLoadPackageDefinition`

```typescript
onLoadPackageDefinition: (pkg, server) => {
  new ReflectionService(pkg).addToServer(server);
},
```

This exposes server reflection so tools like `grpcurl`, `Postman`, and `Evans` can introspect the schema at runtime. Omit it only for internal services that are intentionally opaque. If you're also exposing a health check, add `grpc-health-check` in the same callback — both can coexist on the same server instance.

The callback fires once per channel creation, not per request. Instantiating `ReflectionService` here is cheap.

## Multi-Package in a Single Client

When a remote service serves multiple `.proto` files under different package names, pass parallel arrays:

```typescript
options: {
  package: ['pkg.users', 'pkg.notifications'],
  protoPath: [
    join(__dirname, '../proto/users.proto'),
    join(__dirname, '../proto/notifications.proto'),
  ],
}
```

Order matters: `package[i]` must match the `package` declaration in `protoPath[i]`. Mismatches cause silent service resolution failures at `getService()`.

## Token Injection: String vs Symbol

Use string tokens (`'MY_PACKAGE'`) not `Symbol('MY_PACKAGE')`. `Symbol` creates a unique reference per module load — when `@Inject(MY_PACKAGE_TOKEN)` is used across different files that each call `Symbol('MY_PACKAGE')`, they produce different symbols and the injection silently fails. String tokens are compared by value and work across module boundaries without sharing a reference.

Convention: `SCREAMING_SNAKE_CASE` matching the proto package name, suffixed with `_PACKAGE` when ambiguous.

## `ClientGrpc.getService<T>()` in `onModuleInit`, Not the Constructor

`getService<T>()` must be called in `onModuleInit`, not in the constructor. The `ClientGrpc` proxy is not fully initialised until the NestJS DI lifecycle completes. Calling it in the constructor will return a stub that throws on the first RPC.

```typescript
export class FeatureService implements OnModuleInit {
  private svc: MyServiceClient;

  constructor(@Inject('MY_PACKAGE') private readonly client: ClientGrpc) {}

  onModuleInit() {
    // 'MyService' must match the service name in the .proto file exactly
    this.svc = this.client.getService<MyServiceClient>('MyService');
  }
}
```

## `lastValueFrom(observable)` for gRPC Calls

Unary gRPC calls return `Observable<T>` from NestJS's gRPC client. Wrap with `lastValueFrom` (RxJS 7+) to get a Promise. `firstValueFrom` works identically for unary calls. Do not subscribe manually — it bypasses async/await error propagation.

## Proto Files and `nest build`

`nest build` runs `tsc` and copies nothing. `.proto` files referenced via `join(__dirname, ...)` must exist in `dist/` at the same relative path. Failure mode is a runtime crash at channel creation, not at compile time.

In Docker multi-stage builds, copy explicitly after `npm run build`:

```dockerfile
RUN cp -r src/proto dist/proto
```

For local development with `nest start --watch`, configure `nest-cli.json`:

```json
{
  "compilerOptions": {
    "assets": [{ "include": "proto/**/*", "outDir": "dist" }],
    "watchAssets": true
  }
}
```

`assets` in `nest-cli.json` handles both `nest build` and `nest start --watch`. The Dockerfile copy is still needed because Docker builds don't use `nest-cli.json` asset pipeline unless you run `nest build` directly (not `tsc`).

## Error Handling: gRPC Status Codes vs HTTP

gRPC errors carry a numeric `code` (from `@grpc/grpc-js` `Status` enum) and a `details` string. They do not map cleanly to HTTP status codes. Always catch at the call site and map explicitly:

```typescript
try {
  return await lastValueFrom(this.svc.doSomething(dto));
} catch (error) {
  // error.code is a gRPC Status number, error.details is the message
  throw mapGrpcErrorToHttpException(error.code, error.details ?? error.message);
}
```

Common mappings: `Status.NOT_FOUND` → 404, `Status.UNAUTHENTICATED` → 401, `Status.PERMISSION_DENIED` → 403, `Status.ALREADY_EXISTS` → 409, `Status.UNAVAILABLE` → 503.

Never let raw gRPC errors propagate to HTTP — their shape is not a valid NestJS `HttpException` and will be swallowed by error filters as 500.

If you need observable-based error handling (e.g. retry logic), use `catchError` in a pipe before `lastValueFrom`:

```typescript
lastValueFrom(
  this.svc.doSomething(dto).pipe(
    catchError((err) => throwError(() => mapGrpcErrorToHttpException(err.code, err.details))),
  ),
)
```

## `StandardResponse` Pattern: `{ status, message, code, data }`

Pros: uniform shape across all gRPC services, easy to log and forward as-is, `data` as a JSON string avoids proto schema evolution friction.

Cons: `data` as a string breaks type safety — callers must `JSON.parse` and cast. Protobuf's native message types give better contract enforcement at the gRPC layer and generate typed client stubs. Use `StandardResponse` when the consuming service is the sole owner and typed responses would require frequent proto changes; use typed messages when the contract is shared across multiple teams or services.

If using `StandardResponse`, validate `status === true` before parsing `data` — a `status: false` response is a business-level error, not a transport error, and won't throw in `lastValueFrom`.
