# AsyncLocalStorage — Critical Gotchas

## 1. `getStore()` returns `undefined` outside a `run()` scope

Any code that runs before middleware executes (bootstrap logs, module initializers, health
checks that bypass middleware, unit tests) will receive `undefined` from `getStore()`. Every
call site must apply a fallback:

```typescript
// WRONG — crashes if called outside a request
const { traceId } = traceStorage.getStore();

// CORRECT — always safe
const { traceId, spanId } = traceStorage.getStore() ?? { traceId: 'unknown', spanId: 'unknown' };
```

In unit tests, call `traceStorage.run(mockContext, () => { /* test body */ })` to simulate a
live request scope, or use the fallback value and assert against `'unknown'`.

## 2. ALS does not survive `setTimeout` / `setInterval`

Node.js's `AsyncLocalStorage` propagates context through `async`/`await` and Promises, but not
into callbacks scheduled by `setTimeout` or `setInterval` when those callbacks run after the
originating `run()` scope has already resolved. Capture and re-enter explicitly:

```typescript
// WRONG — getStore() returns undefined inside the callback
setTimeout(() => {
  const { traceId } = traceStorage.getStore(); // undefined
  doWork(traceId);
}, 1000);

// CORRECT — capture before scheduling, re-enter inside the callback
const ctx = traceStorage.getStore();
setTimeout(() => {
  if (ctx) traceStorage.run(ctx, () => doWork());
  else doWork();
}, 1000);
```

## 3. Recurring jobs: use `enterWith`

When a job itself defines the context boundary (no incoming request sets up the store), call
`als.enterWith(ctx)` at the top of the job. Unlike `run()`, `enterWith` mutates the current
async context in place rather than opening a new scope — appropriate when the job is the
outermost boundary:

```typescript
// scheduled-job.service.ts
async runAuditJob(): Promise<void> {
  const ctx = { traceId: uuidv4().replace(/-/g, '').slice(0, 32), spanId: '...' };
  traceStorage.enterWith(ctx);      // context is now active for the rest of this async chain
  await this.processRecords();      // getStore() works here
}
```

Do not use `enterWith` inside a normal request flow — use `run()` there to keep scopes
properly bounded.

## 4. ALS does not cross `worker_threads` boundaries

`AsyncLocalStorage` state is per-thread. If you spawn a `Worker`, the store from the parent
thread is not available inside the worker:

```typescript
// WRONG — worker receives undefined from getStore()
const worker = new Worker('./worker.js');

// CORRECT — serialize context into the worker message, reconstruct inside
const ctx = traceStorage.getStore();
const worker = new Worker('./worker.js', {
  workerData: { traceId: ctx?.traceId, spanId: ctx?.spanId },
});

// inside worker.js
import { workerData } from 'worker_threads';
traceStorage.run({ traceId: workerData.traceId, spanId: workerData.spanId }, () => {
  doWork();
});
```

## 5. Do not read the store in constructors

Class constructors run at DI resolution time, once per singleton lifetime, before any request
has been received. The store is always `undefined` at that point:

```typescript
// WRONG — traceId is captured once as undefined, never updates
@Injectable()
export class BadLogger {
  private readonly traceId = traceStorage.getStore()?.traceId; // always undefined
}

// CORRECT — read inside the method, called during an active request
@Injectable()
export class GoodLogger {
  log(msg: string): void {
    const { traceId } = traceStorage.getStore() ?? { traceId: '-' };
    // ...
  }
}
```

## 6. Nested `run()` shadows the outer store

Each `als.run(store, fn)` call creates a new scope. Code inside `fn` — and all async work it
spawns — sees the inner store, not the outer one. If you accidentally nest `run()` calls, the
inner userId overwrites the outer one for the entire downstream chain:

```typescript
// Outer run — userId = 'alice'
auditCtx.runWithUserId('alice', () => {
  // Inner run — userId = 'bob' shadows 'alice' for ALL async work inside
  auditCtx.runWithUserId('bob', () => {
    auditCtx.getUserId(); // 'bob', not 'alice'
    doMoreWork();         // also sees 'bob'
  });
});
```

Structure your application so `run()` is called exactly once per request, at the outermost
boundary (middleware or interceptor). Do not call it again deeper in the stack.

## 7. TypeORM Subscribers — DI is not available in constructors

TypeORM instantiates `@EventSubscriber` classes itself, outside the NestJS DI container.
Injecting via the constructor does not work. Instead, import the ALS reference or singleton
service at module scope:

```typescript
// audit-context.singleton.ts — re-export the service instance after bootstrap
import { AuditContextService } from './audit-context.service';
export let auditContextService: AuditContextService;
export function setAuditContextService(svc: AuditContextService): void {
  auditContextService = svc;
}
```

```typescript
// app.module.ts — call setAuditContextService in onModuleInit
export class AppModule implements OnModuleInit {
  constructor(private readonly auditCtx: AuditContextService) {}
  onModuleInit(): void { setAuditContextService(this.auditCtx); }
}
```

```typescript
// audit.subscriber.ts
import { EntitySubscriberInterface, EventSubscriber, InsertEvent } from 'typeorm';
import { auditContextService } from './audit-context.singleton';

@EventSubscriber()
export class AuditSubscriber implements EntitySubscriberInterface {
  beforeInsert(event: InsertEvent<any>): void {
    event.entity.createdBy = auditContextService?.getUserId() ?? 'system';
  }
}
```

Alternatively, use the module-level singleton pattern (`traceStorage` exported directly) and
import it without going through DI at all.

## 8. Middleware must be registered in AppModule

`TraceContextMiddleware` must be applied in `AppModule.configure()`, not in a feature module's
`configure()`. Feature module middleware runs in an unpredictable order relative to AppModule
middleware and may not cover all routes. NestJS executes middleware before guards and
interceptors, so registration in AppModule guarantees the store is always populated:

```typescript
// app.module.ts
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer.apply(TraceContextMiddleware).forRoutes('*');
  }
}
```

## Checklist

- [ ] Every `getStore()` call has a `?? defaultValue` fallback
- [ ] `setTimeout`/`setInterval` callbacks that need context re-enter with `run()` or `enterWith()`
- [ ] Worker threads receive context as message payload and reconstruct the store internally
- [ ] No store reads in class constructors — only in method bodies
- [ ] `run()` is called exactly once per request, at the outermost boundary
- [ ] TypeORM Subscribers import the ALS reference or singleton service at module scope, not via NestJS DI
