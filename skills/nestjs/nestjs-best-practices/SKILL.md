---
name: nestjs-best-practices
description: NestJS best practices — logging, error handling, DTO validation, Swagger documentation, module design, and API contract conventions. Use when writing or reviewing controllers, services, DTOs, modules, or Swagger decorators.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS Best Practices — NestJS + TypeORM APIs

Rules derived from audit and implementation experience on production NestJS APIs. These complement the TypeORM skill (`typeorm-best-practices`) which covers the DB layer.

## Reference docs

| Topic | File |
|---|---|
| Logger pattern, error exposure, exception semantics | `docs/logging-and-errors.md` |
| DTO validators, type decorators, class-validator alignment | `docs/dto-validation.md` |
| Module encapsulation, entity-only modules, exports | `docs/module-design.md` |
| Controller return types, Swagger, null fields, breaking changes | `docs/api-contract.md` |

---

## Quick rules

- `logger.error` always takes `(context, error)` — two args, never one.
- Never put `error.message` in an HTTP response — it leaks internal details.
- Every controller method must have an explicit TypeScript return type.
- `@IsOptional()` only on columns that are actually nullable in the DB.
- Pending/unknown fields in API responses → `null` + `nullable: true`, never a placeholder string.
- Entity-only modules (no service, no repository) must not `export: [TypeOrmModule]`.
- Filtered list endpoints throw `NotFoundException` only when zero results is a business error, not a normal empty state — document the choice explicitly.

## Typing — never use `any`

`strictNullChecks: false` and `noImplicitAny: false` mean the compiler won't catch `any` automatically — that makes the discipline more important, not less.

### Production code

| Anti-pattern | Correct alternative |
|---|---|
| `const params: any[] = []` (SQL params) | `const params: unknown[] = []` |
| `catch (error: any)` | `catch (error)` — no annotation needed with `noImplicitAny: false` |
| `return rows as unknown as IFoo[]` | Change the method's return type to match what TypeORM actually returns |
| `catch (error) { ... error.message }` | `const msg = error instanceof Error ? error.message : String(error)` |
| Repository `findOne` returns `T` | Declare `Promise<T \| null>` — TypeORM returns `null`, services must guard |
| DTO field `nullable: true` in `@ApiProperty` but typed `string` | Add `\| null` to the TypeScript property type |

### Test / spec files

Never use `{} as any` or `entity as any` to build mock objects. Use a typed factory instead:

```typescript
// Correct — makeRefundType pattern (gold standard)
const makeRefundType = (overrides: Partial<RefundType> = {}): RefundType => ({
  rtyId: 1,
  rtyCode: 'REFUND',
  rtyName: 'Refund',
  rtyDescription: 'Desc',
  rtyScope: 'individual',
  rtyBalanceType: 'DEBIT',
  rtyActive: true,
  rtyCreatedAt: new Date('2026-01-01'),
  rtyUpdatedAt: new Date('2026-01-01'),
  ...overrides,
});

// Wrong
const refundType = { rtyCode: 'RF' } as any;
```

Rules for factories:
- Return type is the real entity class (e.g. `(): RefundType`), not `any`.
- Provide **all** required entity fields so no cast is needed.
- Accept `overrides: Partial<T> = {}` for per-test customisation.
- When a relation must be `null` in tests, cast it at the field level with `null as unknown as RelationType`, not at the object level.

When `as any` is unavoidable (e.g. intentional type-coercion test), use the narrowest cast possible: `'5' as unknown as number` documents intent; `'5' as any` silences the compiler without explaining why.
