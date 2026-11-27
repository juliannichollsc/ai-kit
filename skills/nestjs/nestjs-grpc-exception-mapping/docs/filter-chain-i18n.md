# Exception Filter Chain + i18n Validation

## Filter Registration Order

NestJS applies `APP_FILTER` providers in **reverse registration order** at the global scope. The last provider registered is the outermost catcher — it executes first and wraps all inner filters. Register `GrpcExceptionFilter` first (inner) and `AllExceptionsFilter` last (outer):

```typescript
providers: [
  { provide: APP_FILTER, useClass: GrpcExceptionFilter },  // registered first → inner layer
  { provide: APP_FILTER, useClass: AllExceptionsFilter },  // registered last  → outer layer
],
```

Execution flow for a raw gRPC error:
1. `AllExceptionsFilter.catch` is entered first (outermost).
2. It does not recognise the shape and would mishandle it — but `GrpcExceptionFilter` intercepts it before that point because NestJS evaluates inner filters before outer ones for the same exception instance.
3. `GrpcExceptionFilter` converts it to an `HttpException` and writes the response.

Execution flow for an unknown exception:
1. `GrpcExceptionFilter` receives it, does not match either gRPC shape, and **re-throws**.
2. `AllExceptionsFilter` catches the re-thrown value and handles it.

The re-throw in `GrpcExceptionFilter` is not optional — omitting it causes the framework to emit an empty 200 response because no filter wrote to the `Response` object.

## Detecting `I18nValidationException` by Name

Do not use `instanceof I18nValidationException` in a filter that lives in a different module from where `nestjs-i18n` registers the class. The import may resolve to a different class reference across module boundaries, making `instanceof` silently return `false`.

Check by name instead:

```typescript
if ((exception as any).name === 'I18nValidationException') {
  // safe to access exception.errors here
}
```

This works reliably regardless of where the filter module is loaded.

## Constraint Message Format and i18n Translation

The translation key and optional metadata are packed into a single constraint string using `|` as a separator:

```
'validation.KEY|{"property":"value","min":1}'
```

The filter owns the parsing contract. Enforce this format in every class-validator message factory that needs i18n:

```typescript
// In the validator decorator (message factory side)
message: (args) => `validation.MIN_LENGTH|${JSON.stringify({ min: args.constraints[0] })}`,
```

Parsing and translating inside `AllExceptionsFilter`:

```typescript
const errors = (exception as any).errors.flatMap((e: any) =>
  Object.values(e.constraints ?? {}).map((constraint: any) => {
    const [key, rawMeta] = (constraint as string).split('|');
    const meta = rawMeta ? JSON.parse(rawMeta) : {};
    return i18n.translate(key, {
      lang,
      args: { property: e.property, ...meta },
    });
  }),
);
```

If the separator is missing (plain string constraint), the split produces a single-element array and `rawMeta` is `undefined` — `JSON.parse` is never called and the key is passed as-is to `translate`. This makes the format backward-compatible with non-i18n constraints.

## `AllExceptionsFilter` with `I18nService`

`AllExceptionsFilter` requires both `HttpAdapterHost` and `I18nService`. Because `I18nService` is not available as a simple token before the i18n module is fully initialised, inject via `useFactory` rather than `useClass`:

```typescript
import { APP_FILTER } from '@nestjs/core';
import { HttpAdapterHost } from '@nestjs/core';
import { I18nService } from 'nestjs-i18n';

providers: [
  { provide: APP_FILTER, useClass: GrpcExceptionFilter },
  {
    provide: APP_FILTER,
    useFactory: (httpAdapterHost: HttpAdapterHost, i18n: I18nService) =>
      new AllExceptionsFilter(httpAdapterHost, i18n),
    inject: [HttpAdapterHost, I18nService],
  },
],
```

`useClass` on `AllExceptionsFilter` would require NestJS to resolve `I18nService` via the standard DI constructor path. This can fail with a circular dependency or a "not yet initialised" error during bootstrap if `I18nModule` registers after `AppModule` completes the filter provider scan. `useFactory` defers construction until all injected tokens are available.

## What Happens When `GrpcExceptionFilter` Fails to Re-throw

| `GrpcExceptionFilter` behaviour | Client receives | `AllExceptionsFilter` executes |
|---|---|---|
| Converts gRPC error, writes response | Correct HTTP status | No |
| Re-throws unknown exception | Delegated to outer filter | Yes |
| Swallows unknown exception (bug) | Empty 200 | No |

The empty 200 scenario is the hardest to diagnose because no error appears in logs — the filter simply returns without writing anything. Always verify the `else { throw exception; }` branch is present and unreachable paths do not fall through silently.

## Anti-patterns

**`@Catch(RpcException)` on the gRPC filter.** Raw gRPC errors are plain objects, not `RpcException` instances. A typed catch decorator will never receive them. Use `@Catch()` with no arguments and inspect the shape at runtime.

**`response.status(status).json(body)` inside the filter.** This is Express-specific. Use `httpAdapter.reply(ctx.getResponse(), body, status)` from `HttpAdapterHost` — it works correctly under both Express and Fastify without changes.

**Mapping all unrecognised values to 500 without logging.** Silent fallbacks hide newly introduced gRPC status codes or `RpcException` domain codes that were never added to the map. Always log the raw `code` value before returning `InternalServerErrorException`.

**Duplicating `mapErrorCodeToException` inline.** If the mapping lives in two places, they diverge. Export it from a shared utility and import it in both filters.

**Checking `instanceof I18nValidationException` across module boundaries.** Use name checking (`exception.name === 'I18nValidationException'`) for safety.
