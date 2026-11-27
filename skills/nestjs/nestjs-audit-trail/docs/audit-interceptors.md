# Audit Interceptors — HTTP and gRPC

## Purpose

These two interceptors are the only write path into `AuditContextService`. They extract `userId` from the inbound request — gRPC metadata or HTTP headers/cookies — and call `runWithUserId(userId, () => next.handle())` to establish the async context for the entire downstream call tree, including TypeORM subscriber hooks.

Both are registered as `APP_INTERCEPTOR` in `AppModule`. The gRPC interceptor is registered first so it runs outermost for RPC calls.

---

## `AuditGrpcInterceptor`

```ts
// audit/interceptors/audit-grpc.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable } from 'rxjs';
import { Metadata } from '@grpc/grpc-js';
import { AuditContextService } from '../audit-context.service';

@Injectable()
export class AuditGrpcInterceptor implements NestInterceptor {
  constructor(private readonly auditContextService: AuditContextService) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    if (context.getType() !== 'rpc') {
      return next.handle();
    }

    const metadata: Metadata | undefined = context.getArgs()?.[1];
    const userIdValues = metadata?.get('user-id');
    const userId = userIdValues?.[0]?.toString() ?? 'system';

    return this.auditContextService.runWithUserId(userId, () => next.handle());
  }
}
```

### Key decisions

**`context.getType() !== 'rpc'` guard**

Both interceptors are registered globally. Each must bail out for the context type it does not own. Without the guard, the gRPC interceptor would attempt to read gRPC `Metadata` from an HTTP request — where `context.getArgs()[1]` is the HTTP response, not metadata.

**`context.getArgs()?.[1]`**

NestJS passes gRPC handler arguments as `[request, metadata, call]`. Index `1` is always the gRPC `Metadata` object. Optional chaining handles the case where the args array is unexpectedly short.

**`metadata.get('user-id')` returns `MetadataValue[]`**

The gRPC `Metadata` API always returns an array. Take `[0]` — a single value is always sent by well-behaved clients. Call `.toString()` because `MetadataValue` is `string | Buffer`; a `Buffer` converts cleanly.

**`'system'` as the fallback**

If the caller sends no `user-id` header, the action is attributed to `'system'`. The subscriber always receives a non-null string. Using `null` would require nullable handling throughout the subscriber and the `AuditLog` entity.

---

## `AuditHttpInterceptor`

```ts
// audit/interceptors/audit-http.interceptor.ts
import {
  Injectable, NestInterceptor, ExecutionContext, CallHandler,
  Inject, OnModuleInit,
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { lastValueFrom } from 'rxjs';
import { ClientGrpc } from '@nestjs/microservices';
import { Request } from 'express';
import { AuditContextService } from '../audit-context.service';
import { AUTH_SERVICE } from '../audit.constants';

interface AuthServiceClient {
  VerifyToken(data: { token: string }): Observable<{ userId?: string }>;
}

@Injectable()
export class AuditHttpInterceptor implements NestInterceptor, OnModuleInit {
  private authClient: AuthServiceClient;

  constructor(
    @Inject(AUTH_SERVICE) private readonly grpcClient: ClientGrpc,
    private readonly auditContextService: AuditContextService,
  ) {}

  onModuleInit() {
    this.authClient = this.grpcClient.getService<AuthServiceClient>('AuthService');
  }

  async intercept(
    context: ExecutionContext,
    next: CallHandler,
  ): Promise<Observable<any>> {
    if (context.getType() !== 'http') {
      return next.handle();
    }

    const req = context.switchToHttp().getRequest<Request>();
    let userId = 'system';

    try {
      if ((req as any)['user']?.id) {
        // Priority 1: resolved by an upstream auth guard
        userId = (req as any)['user'].id;
      } else {
        // Priority 2: Authorization: Bearer <token>
        const bearer = req.headers['authorization']?.replace('Bearer ', '').trim();
        // Priority 3: cookie
        const cookie = (req as any).cookies?.['accessToken'];
        const token = bearer || cookie;

        if (token) {
          const result = await lastValueFrom(
            this.authClient.VerifyToken({ token }),
          );
          userId = result.userId ?? 'system';
        }
      }
    } catch {
      userId = 'system';
    }

    return this.auditContextService.runWithUserId(userId, () => next.handle());
  }
}
```

### Key decisions

**`OnModuleInit` for the gRPC stub**

`ClientGrpc.getService()` must not be called in the constructor — the gRPC client may not be connected yet. `OnModuleInit` is called after all providers are instantiated and the module graph is resolved. This avoids the circular initialization window.

**Fallback order**

| Priority | Source | Condition |
|---|---|---|
| 1 | `req.user.id` | Set by a NestJS auth guard that ran before this interceptor |
| 2 | `Authorization: Bearer <token>` | HTTP header present |
| 3 | `accessToken` cookie | No Bearer header but cookie present |
| 4 | `'system'` | No token found, or token verification failed |

**Why `'system'` and not `null`?**

The `AuditLog` entity's `userId` column is non-nullable. If the subscriber tried to save `null`, TypeORM would throw a constraint error inside a fire-and-forget call that swallows exceptions — making the audit failure silent and hard to debug. `'system'` is always a valid, searchable attribution for automated or unauthenticated actions.

**`lastValueFrom()` + try/catch**

`this.authClient.VerifyToken()` returns an `Observable`. `lastValueFrom` converts it to a `Promise` so the interceptor can `await` it inside an `async` function. The entire resolution block is wrapped in try/catch: a network error, timeout, or invalid token must never propagate — it falls through to `'system'`.

**NEVER block the request**

The interceptor's job is to enrich context, not to authenticate. Authentication is the responsibility of guards. If `VerifyToken` fails for any reason, the request proceeds with `userId = 'system'`. This means audit trails work even when the auth service is temporarily unavailable.

**`runWithUserId(userId, () => next.handle())`**

`AuditContextService.runWithUserId` calls `als.run({ userId }, fn)`. `als.run()` is synchronous — it sets up the store and immediately calls `fn`. `fn` here is `() => next.handle()`, which returns an `Observable`. The async context is active for the entire Observable chain because Node's `AsyncLocalStorage` propagates through microtask and I/O callbacks that originate inside the `run()` scope — including every `await` inside the service layer and every TypeORM hook triggered by those `await`s.

---

## Registration in `AppModule`

```ts
// app.module.ts
import { AuditGrpcInterceptor } from './audit/interceptors/audit-grpc.interceptor';
import { AuditHttpInterceptor } from './audit/interceptors/audit-http.interceptor';

@Module({
  imports: [AuditModule, ...],
  providers: [
    { provide: APP_INTERCEPTOR, useClass: AuditGrpcInterceptor },
    { provide: APP_INTERCEPTOR, useClass: AuditHttpInterceptor },
  ],
})
export class AppModule {}
```

gRPC interceptor is listed first. NestJS executes `APP_INTERCEPTOR` providers in registration order (outermost first). For an RPC call, `AuditGrpcInterceptor` sets the context, then `AuditHttpInterceptor` sees `context.getType() !== 'http'` and passes through. For HTTP calls, the reverse applies.
