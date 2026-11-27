---
name: stored-procedure-repository
description: >
  Pattern for modules that call PostgreSQL stored procedures via DataSource.query()
  instead of entity-based TypeORM repositories. Covers useFactory module wiring,
  OUT-parameter CALL syntax, result mapping, and unit test strategy.
  Use when implementing any endpoint that delegates to a stored procedure rather
  than direct entity CRUD. Apply when creating or reviewing procedure-backed
  modules with no @Entity of their own.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Stored Procedure Repository Pattern

## When to use this pattern

Use when the domain operation is owned by a database stored procedure (e.g. multi-table
status updates, audited writes) and the module does not need a TypeORM entity of its own.

**Do not** use `TypeOrmModule.forFeature` — there is no entity to register.

---

## Module wiring — useFactory + getDataSourceToken

Because there is no entity, the repository cannot use `@InjectRepository`.
It injects `DataSource` directly via `useFactory`:

```typescript
// suspension.module.ts
import { Module } from '@nestjs/common';
import { getDataSourceToken } from '@nestjs/typeorm';
import { DataSource } from 'typeorm';
import { EDataBases } from '../../common/enums/databases.enum';
import { SuspensionController } from './suspension.controller';
import { SuspensionService } from './suspension.service';
import { SuspensionRepository } from './repository/suspension.repository';

@Module({
  controllers: [SuspensionController],
  providers: [
    SuspensionService,
    {
      provide: SuspensionRepository,
      useFactory: (dataSource: DataSource) =>
        new SuspensionRepository(dataSource),
      inject: [getDataSourceToken(EDataBases.primary)],
    },
  ],
})
export class SuspensionModule {}
```

Always pass `EDataBases.primary` to `getDataSourceToken` — omitting it resolves
the wrong connection.

---

## Repository — DataSource constructor injection

```typescript
// suspension.repository.ts
import { Injectable, Logger } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { ISuspensionResult } from '../interfaces/suspension.interface';

@Injectable()
export class SuspensionRepository {
  private readonly logger = new Logger(SuspensionRepository.name);

  constructor(private readonly dataSource: DataSource) {}

  async suspendOrder(
    userId: number,
    productId: number,
    reason: string,
  ): Promise<ISuspensionResult> {
    try {
      const result = await this.dataSource.query(
        'CALL suspend_user_orders_for_product($1, $2, $3, NULL)',
        [userId, productId, reason],
      );
      return { oStatus: result[0]?.o_status ?? null };
    } catch (error) {
      this.logger.error('SuspensionRepository->suspendOrder', error);
      throw error;
    }
  }
}
```

**OUT parameter syntax:** PostgreSQL stored procedures return OUT params as an extra
result column. Pass `NULL` as a positional placeholder for each OUT param:
`CALL proc($1, $2, $3, NULL)` — the `NULL` slot is filled by the DB with the actual
OUT value, which comes back in `result[0]`.

Map OUT param snake_case to camelCase in the return statement (`o_status` → `oStatus`).
Use `?? null` to handle absent fields safely.

---

## Service — default argument pattern

The service owns default values; the repository always receives a concrete value:

```typescript
async suspendOrder(
  userId: number,
  productId: number,
  reason?: string,
): Promise<ISuspensionResult> {
  try {
    return await this.suspensionRepository.suspendOrder(
      userId,
      productId,
      reason ?? 'Suspendido por revisor',  // ← default here, not in repo
    );
  } catch (error) {
    this.logger.error('SuspensionService->suspendOrder', error);
    throw new BadRequestException('Error suspending orders');
  }
}
```

---

## Interface

Define a minimal result interface matching the OUT params:

```typescript
export interface ISuspensionResult {
  oStatus: string;
}
```

---

## Unit test strategy

Mock only `Pick<DataSource, 'query'>` — don't mock the full DataSource:

```typescript
let mockDataSource: jest.Mocked<Pick<DataSource, 'query'>>;

beforeEach(() => {
  mockDataSource = { query: jest.fn() };
  repository = new SuspensionRepository(mockDataSource as unknown as DataSource);
  jest.spyOn(Logger.prototype, 'error').mockImplementation(() => undefined);
});
```

Key test cases for the repository layer:
- Verifies exact SQL string and parameter array passed to `dataSource.query`
- `result[0]?.o_status ?? null` mapping (when `o_status` is null vs. set)
- Error is rethrown as-is (identity check: `caughtError === originalError`)
- Logger called before rethrow

Key test cases for the service layer:
- Default reason `'Suspendido por revisor'` applied when `reason` is `undefined`
- Explicit reason passed through unchanged
- Repository error → `BadRequestException` (not rethrow)

---

## Checklist: adding a new stored procedure module

- [ ] No `TypeOrmModule.forFeature` import in the module
- [ ] Module uses `useFactory` + `getDataSourceToken(EDataBases.primary)` to provide the repository
- [ ] Repository constructor takes `DataSource`, not `Repository<T>`
- [ ] OUT params passed as `NULL` positional placeholders in the `CALL` string
- [ ] `result[0]?.field ?? null` pattern for OUT param extraction
- [ ] Service owns the default argument; repository receives concrete values only
- [ ] Interface named `I<Module>Result` with camelCase fields
