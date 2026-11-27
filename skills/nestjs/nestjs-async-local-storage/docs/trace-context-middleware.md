# Trace Context Middleware + W3C Traceparent

## The module-level singleton

Instantiate ALS once at module scope and export the reference directly. Because NestJS modules
are singletons within a process, every file that imports this reference gets the same instance.
No DI token is needed when only the middleware writes and everything else reads via the import.

```typescript
// trace-context.storage.ts
import { AsyncLocalStorage } from 'async_hooks';

export interface TraceContext {
  traceId: string;
  spanId: string;
  requestId: string;
}

export const traceStorage = new AsyncLocalStorage<TraceContext>();
```

Do not wrap this in a provider with `useClass` or `useFactory(() => new AsyncLocalStorage())`.
A factory creates a new instance per injection; `useValue` or a direct export produces one
shared instance. For trace context the direct export is simpler.

## W3C traceparent format

The `traceparent` header follows the format:

```
00-{traceId(32 hex chars)}-{spanId(16 hex chars)}-{flags(2 hex chars)}
```

Split by `-`, then:
- index 1 → `traceId` (32-character hex)
- index 2 → `spanId` (16-character hex)

Example: `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`

## TraceContextMiddleware

```typescript
// trace-context.middleware.ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { v4 as uuidv4 } from 'uuid';
import { traceStorage } from './trace-context.storage';

@Injectable()
export class TraceContextMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction): void {
    const traceparent = req.header('traceparent');
    const requestId = uuidv4();
    const fallbackId = requestId.replace(/-/g, '');

    const traceId =
      req.header('x-trace-id') ??
      (traceparent ? traceparent.split('-')[1] : fallbackId.slice(0, 32));

    const spanId =
      req.header('x-span-id') ??
      (traceparent ? traceparent.split('-')[2] : fallbackId.slice(0, 16));

    traceStorage.run({ traceId, spanId, requestId }, () => next());
  }
}
```

Order of precedence for `traceId`:
1. `x-trace-id` header (explicit override)
2. `traceparent` header, field at index 1
3. Derived from a fresh UUID (guaranteed 32 hex chars)

## Wiring in AppModule

`TraceContextMiddleware` must be registered in `AppModule`, not in a feature module. NestJS
executes middleware before guards and interceptors, so registering here guarantees the store
is populated for every downstream layer.

```typescript
// app.module.ts
import { MiddlewareConsumer, Module, NestModule } from '@nestjs/common';
import { TraceContextMiddleware } from './trace-context.middleware';

@Module({ /* imports, providers, controllers */ })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer.apply(TraceContextMiddleware).forRoutes('*');
  }
}
```

## Logger integration

Read the store inside each log method — not in the constructor. The constructor runs once
at DI resolution time, before any `run()` scope has been entered. A reference captured there
will always be `undefined`.

```typescript
// app-logger.service.ts
import { Injectable, LoggerService } from '@nestjs/common';
import { traceStorage } from './trace-context.storage';

@Injectable()
export class AppLogger implements LoggerService {
  // CORRECT: read inside the method body, called during a live request
  log(message: string, context?: string): void {
    const { traceId, spanId } = traceStorage.getStore() ?? { traceId: '-', spanId: '-' };
    console.log(JSON.stringify({ level: 'info', message, context, traceId, spanId }));
  }

  error(message: string, trace?: string, context?: string): void {
    const { traceId, spanId } = traceStorage.getStore() ?? { traceId: '-', spanId: '-' };
    console.error(JSON.stringify({ level: 'error', message, trace, context, traceId, spanId }));
  }

  warn(message: string, context?: string): void {
    const { traceId, spanId } = traceStorage.getStore() ?? { traceId: '-', spanId: '-' };
    console.warn(JSON.stringify({ level: 'warn', message, context, traceId, spanId }));
  }
}
```

The `?? { traceId: '-', spanId: '-' }` fallback handles calls that happen outside a request
scope (e.g., bootstrap logs, health-check probes that bypass middleware, unit tests).

## Reading trace context in a service

```typescript
// some.service.ts
import { Injectable } from '@nestjs/common';
import { traceStorage } from './trace-context.storage';

@Injectable()
export class SomeService {
  doWork(): void {
    // Always destructure inside the method — store is only valid during a request
    const { traceId, spanId } = traceStorage.getStore() ?? { traceId: '-', spanId: '-' };
    // use traceId and spanId for correlation
  }
}
```
