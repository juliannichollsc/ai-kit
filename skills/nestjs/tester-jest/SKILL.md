---
name: tester-jest
description: Jest unit testing patterns for NestJS + TypeORM APIs. Covers factory functions, layer-by-layer mocking, coverage targets, and the typing rules to enforce. Consult when writing or reviewing *.spec.ts files.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Jest Unit Testing — NestJS + TypeORM

> Full patterns live in `docs/` next to this file. This file is the entry point.

## Quick reference

| Layer | Mock target | Token |
|---|---|---|
| Service | Module repository class (e.g. `BalancesRepository`) | Direct `provide: BalancesRepository` |
| Repository | TypeORM `Repository<T>` | `getRepositoryToken(Entity, EDataBases.primary)` |
| Controller | Service class | Direct `provide: BalancesService` |

Always include the connection name in `getRepositoryToken` — omitting it resolves the wrong token.

## Factory function pattern (mandatory)

Never construct mocks with `{} as any`. Use a typed factory that provides all entity fields:

```typescript
const makeBalance = (overrides: Partial<Balance> = {}): Balance => ({
  rfdId: 1,
  rfdCustomerId: 101,
  rfdOriginalAmount: 1000,
  rfdRemainingAmount: 1000,
  rfdStatus: 'active',
  rfdCreatedAt: new Date('2026-01-01'),
  rfdUpdatedAt: new Date('2026-01-01'),
  refundType: null as unknown as RefundType,
  user: null as unknown as User,
  ...overrides,
}) as Balance;
```

Rules: return type = real entity; all required fields present; `overrides: Partial<T> = {}` for customisation. See `docs/factory-patterns.md` for all project factories.

## DTO arguments

Service/repository methods accept `DeepPartial<T>` or `FindOptionsWhere<T>` — pass typed objects directly without casting:

```typescript
// Correct
await service.create({ nombre: 'RATE_PCT' });
await service.findOneBy({ nombre: 'MISSING' });

// Wrong
await service.create({ nombre: 'RATE_PCT' } as any);
```

When a method takes an interface (e.g. `IEndpoint`), satisfy it explicitly with required fields:
```typescript
service.findOneOrCreate({ funcion: EndPointEnum.ping, tiempoSeg: 0 });
```

## Logger suppression (required in every spec)

```typescript
jest.spyOn(Logger.prototype, 'error').mockImplementation(() => undefined);
```

Add `afterEach(() => jest.clearAllMocks())`.

## Coverage targets

- Services: ≥80% — happy path + NotFoundException + BadRequestException per method.
- Repositories: ≥80% — successful query/save + error rethrow.
- Controllers: ≥70% — input mapping and correct service delegation.

See `docs/coverage-guide.md` for what scenarios to cover per layer.

## What NOT to test

- NestJS pipe resolution or exception filter behaviour — trust the framework.
- TypeORM internals — mock them, don't call the real DB in unit tests.
- Implementation details that change without changing behaviour.

## Further reading

| Topic | Doc |
|---|---|
| Full factory catalogue | `docs/factory-patterns.md` |
| Coverage scenarios per layer | `docs/coverage-guide.md` |
| QueryBuilder mock patterns | `docs/querybuilder-mocks.md` |
