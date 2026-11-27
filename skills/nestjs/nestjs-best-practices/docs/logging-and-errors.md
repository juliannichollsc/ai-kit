# Logging and Error Handling

## Logger pattern — always pass the error object

Every `logger.error` call must include the caught `error` as the second argument. Omitting it means the stack trace and error details are never written to the log files.

```typescript
// WRONG — error detail is lost
} catch (error) {
  this.logger.error('BalancesService->findAll');
  throw error;
}

// CORRECT
} catch (error) {
  this.logger.error('BalancesService->findAll', error);
  throw error;
}
```

Context string format: `'ClassName->methodName'`. This matches the canonical pattern in `OrdersService`.

---

## Never expose `error.message` in HTTP responses

Interpolating `error.message` into exception messages leaks internal error details (table names, column names, stack fragments) to API consumers.

```typescript
// WRONG — leaks DB internals to the caller
throw new BadRequestException(`Error al crear el balance: ${error.message}`);

// CORRECT — opaque, safe message
throw new BadRequestException('Error al crear el balance');
```

The full error is already captured in the log via `logger.error('...', error)`. The HTTP response only needs a human-readable, safe message.

---

## Exception semantics by method type

| Method type | Catch pattern |
|---|---|
| Read (findOne, findAll) | catch → log with error → `throw error` (rethrow as-is) |
| Write (create, update) | catch → log with error → `throw new BadRequestException('...')` |

**Read paths rethrow as-is** so `NotFoundException` propagates correctly through `HttpErrorFilter`. **Write paths** wrap unknowns in `BadRequestException` because a DB constraint violation on create is a client error, not a 500.

---

## NotFoundException — filtered lists vs. single-resource lookups

`NotFoundException` semantics depend on the endpoint type:

| Endpoint type | Zero results | Correct response |
|---|---|---|
| `GET /resource/:id` | ID not found | `404 NotFoundException` |
| `GET /resource` (list, no required filters) | Empty table | `200` with `{ total: 0, items: [] }` |
| `GET /resource` (list, filters required for business context) | No matching records | `404 NotFoundException` — document the behavior |

When a filtered list endpoint throws 404 for zero results (e.g. `GET /audits`), document this as a breaking change in `docs/breaking-changes/` if it changes from the previous `[]` behavior, because the frontend must handle it differently.

---

## NotFoundException must be outside the try block

See `typeorm-best-practices/docs/error-handling-patterns.md` for the canonical pattern. Summary: throw business exceptions **after** the try/catch block, not inside it.

```typescript
// CORRECT — DB errors stay in try; business logic runs outside
let rows: IAuditRow[];
try {
  rows = await this.auditsRepository.findByFilters(filters);
} catch (error) {
  this.logger.error('AuditsService->findByFilters', error);
  throw error;
}
if (rows.length === 0)
  throw new NotFoundException('No audit records found for the given filters');
return rows;
```
