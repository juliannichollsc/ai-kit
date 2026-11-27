# Injectable ALS Provider Pattern

## Provider vs module-level singleton

| | Module-level singleton | Injectable provider |
|---|---|---|
| How registered | `export const als = new AsyncLocalStorage()` | `{ provide: TOKEN, useValue: new AsyncLocalStorage() }` |
| How consumed | Direct ES import | `@Inject(TOKEN)` in constructor |
| Best for | Only the middleware writes; other code just reads | Multiple services need to write or read via DI |
| Module overhead | None | Requires a shared module, one `@Global()` import |

Use the injectable pattern when you want NestJS DI to manage access — for example when an
interceptor sets the context and multiple unrelated services read it through a service wrapper.

## String token — not Symbol

```typescript
// audit-context.tokens.ts
export const AUDIT_CONTEXT = 'AUDIT_CONTEXT';
```

Use a string constant, not a `Symbol`. Symbols are not equal across module boundaries (each
`Symbol('AUDIT_CONTEXT')` call produces a new, unique symbol), so injection would silently
fail when the token is shared between feature modules.

## Provider definition

```typescript
// audit-context.provider.ts
import { AsyncLocalStorage } from 'async_hooks';
import { AUDIT_CONTEXT } from './audit-context.tokens';

export interface AuditContext {
  userId: string;
}

export const AuditContextProvider = {
  provide: AUDIT_CONTEXT,
  useValue: new AsyncLocalStorage<AuditContext>(),
};
```

`useValue` is mandatory here. Never use `useFactory: () => new AsyncLocalStorage()` — a factory
runs once per injection request in the default (singleton) scope but the intent must be explicit.
`useValue` makes the singleton guarantee obvious and avoids accidental scope misconfiguration.

## AuditContextService — the access wrapper

Services that need audit context inject `AuditContextService`, not the raw ALS token. This
keeps the token isolated and gives you a single place to change the context shape.

```typescript
// audit-context.service.ts
import { Inject, Injectable } from '@nestjs/common';
import { AsyncLocalStorage } from 'async_hooks';
import { AUDIT_CONTEXT } from './audit-context.tokens';
import { AuditContext } from './audit-context.provider';

@Injectable()
export class AuditContextService {
  constructor(
    @Inject(AUDIT_CONTEXT)
    private readonly als: AsyncLocalStorage<AuditContext>,
  ) {}

  // Generic T: Observable satisfies T — no special-casing needed for reactive chains
  runWithUserId<T>(userId: string, fn: () => T): T {
    return this.als.run({ userId }, fn);
  }

  getUserId(): string | undefined {
    return this.als.getStore()?.userId;
  }
}
```

`als.run()` is synchronous and returns whatever `fn` returns. When `fn` is `() => next.handle()`
(an RxJS `Observable`), the ALS context persists across the entire observable pipeline because
all subscriptions and emissions remain within the async scope that `run()` establishes.

## Interceptor pattern (gRPC / HTTP / audit)

```typescript
// audit.interceptor.ts
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { Observable } from 'rxjs';
import { AuditContextService } from './audit-context.service';

@Injectable()
export class AuditInterceptor implements NestInterceptor {
  constructor(private readonly auditCtx: AuditContextService) {}

  intercept(ctx: ExecutionContext, next: CallHandler): Observable<unknown> {
    const userId = this.extractUserId(ctx);
    // run() is sync; next.handle() returns Observable — context survives across all emissions
    return this.auditCtx.runWithUserId(userId, () => next.handle());
  }

  private extractUserId(ctx: ExecutionContext): string {
    // Works for both HTTP and gRPC — adjust extraction per transport
    try {
      const req = ctx.switchToHttp().getRequest();
      return req?.user?.id ?? 'anonymous';
    } catch {
      return 'anonymous';
    }
  }
}
```

## @Global module — import once

```typescript
// audit-context.module.ts
import { Global, Module } from '@nestjs/common';
import { AuditContextProvider } from './audit-context.provider';
import { AuditContextService } from './audit-context.service';

@Global()
@Module({
  providers: [AuditContextProvider, AuditContextService],
  exports: [AuditContextService],
})
export class AuditContextModule {}
```

Register `AuditContextModule` once, in `AppModule`. Importing it in a second feature module
causes a duplicate provider error because NestJS will attempt to register the `AUDIT_CONTEXT`
token twice in the global scope.

```typescript
// app.module.ts (excerpt)
@Module({
  imports: [
    AuditContextModule,
    // other feature modules — they receive AuditContextService via @Global()
  ],
})
export class AppModule {}
```

## Reading userId in a service or TypeORM Subscriber

```typescript
// some.service.ts
@Injectable()
export class SomeService {
  constructor(private readonly auditCtx: AuditContextService) {}

  save(entity: SomeEntity): Promise<SomeEntity> {
    const userId = this.auditCtx.getUserId() ?? 'system';
    entity.updatedBy = userId;
    return this.repo.save(entity);
  }
}
```

For TypeORM Subscribers (which are instantiated outside request scope by TypeORM), import
the singleton service reference at module level instead of injecting it. See
[als-gotchas.md](./als-gotchas.md) for the TypeORM Subscriber pattern.
