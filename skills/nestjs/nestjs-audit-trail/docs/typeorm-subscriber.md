# TypeORM Audit Subscriber

## Purpose

The subscriber is the write endpoint for `AuditLog` records. It listens to TypeORM entity lifecycle events (`afterInsert`, `afterUpdate`, `afterRemove`), checks whether the entity is decorated with `@Auditable`, reads the current `userId` from `AuditContextService`, and persists an `AuditLog` row — all without touching the original transaction.

---

## `AuditLog` entity

```ts
// audit/entities/audit-log.entity.ts
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';

@Entity('audit_log')
export class AuditLog {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  action: 'INSERT' | 'UPDATE' | 'REMOVE';

  @Column()
  entityName: string;

  @Column({ nullable: true })
  entityId: string;

  @Column({ type: 'jsonb', nullable: true })
  diff: Record<string, { from: any; to: any }> | null;

  @Column()
  userId: string;

  @CreateDateColumn()
  createdAt: Date;
}
```

`diff` is `jsonb` — PostgreSQL stores it as structured JSON, enabling queries like `diff @> '{"email": {}}'` to find all rows where the email column was changed. `userId` is non-nullable; the interceptors guarantee `'system'` when the real user cannot be determined.

---

## Why not `@EventSubscriber()` from TypeORM

TypeORM's `@EventSubscriber()` decorator registers the class through a static scan of the `entities` or `subscribers` array in the data source configuration. This scan happens before NestJS instantiates providers, so the class is constructed by TypeORM's reflection utilities — not by the NestJS DI container. The subscriber would have no access to `AuditContextService` or `AuditLog` repository injected via `@Injectable()`.

The correct approach is:

1. Declare the class as `@Injectable()` — NestJS builds it, injects all dependencies.
2. Push `this` onto `dataSource.subscribers` in the constructor — TypeORM finds it at runtime via the already-populated array.

---

## Subscriber implementation

```ts
// audit/audit.subscriber.ts
import { Injectable } from '@nestjs/common';
import { InjectDataSource, InjectRepository } from '@nestjs/typeorm';
import {
  DataSource, EntitySubscriberInterface,
  InsertEvent, UpdateEvent, RemoveEvent, Repository,
} from 'typeorm';
import { AuditContextService } from './audit-context.service';
import { AuditLog } from './entities/audit-log.entity';
import { getAuditableOptions, AuditableOptions } from './auditable.decorator';
import { EDataBases } from '../common/enums/databases.enum';

@Injectable()
export class AuditSubscriber implements EntitySubscriberInterface {
  constructor(
    @InjectDataSource(EDataBases.main) dataSource: DataSource,
    private readonly auditContextService: AuditContextService,
    @InjectRepository(AuditLog, EDataBases.main)
    private readonly auditLogRepo: Repository<AuditLog>,
  ) {
    dataSource.subscribers.push(this);
  }

  private getOptions(target: Function): AuditableOptions | null {
    return getAuditableOptions(target) ?? null;
  }

  afterInsert(event: InsertEvent<any>): void {
    const options = this.getOptions(event.metadata.target as Function);
    if (!options) return;

    void this.saveLog('INSERT', event.metadata.name, event.entity?.id, null);
  }

  afterUpdate(event: UpdateEvent<any>): void {
    const options = this.getOptions(event.metadata.target as Function);
    if (!options) return;

    const diff: Record<string, { from: any; to: any }> = {};

    for (const col of event.updatedColumns) {
      if (options.exclude?.includes(col.propertyName)) continue;
      diff[col.propertyName] = {
        from: event.databaseEntity?.[col.propertyName],
        to: event.entity?.[col.propertyName],
      };
    }

    void this.saveLog('UPDATE', event.metadata.name, event.entity?.id, diff);
  }

  afterRemove(event: RemoveEvent<any>): void {
    const options = this.getOptions(event.metadata.target as Function);
    if (!options) return;

    void this.saveLog('REMOVE', event.metadata.name, event.entityId, null);
  }

  private async saveLog(
    action: 'INSERT' | 'UPDATE' | 'REMOVE',
    entityName: string,
    entityId: any,
    diff: Record<string, any> | null,
  ): Promise<void> {
    try {
      const userId = this.auditContextService.getUserId();
      await this.auditLogRepo.save(
        this.auditLogRepo.create({ action, entityName, entityId: String(entityId), diff, userId }),
      );
    } catch (err) {
      // Log but never rethrow — the original transaction must not be affected.
      console.error('[AuditSubscriber] Failed to save audit log', { action, entityName, entityId, err });
    }
  }
}
```

---

## Key decisions

### `dataSource.subscribers.push(this)` in the constructor

TypeORM checks `dataSource.subscribers` at event dispatch time, not at startup. Pushing `this` in the constructor is safe because NestJS calls the constructor after all injected dependencies are resolved. The push happens once; TypeORM calls `afterInsert`/`afterUpdate`/`afterRemove` on every item in the array for every matching event going forward.

### `event.metadata.target as Function`

`EntityMetadata.target` is typed as `Function | string`. In practice it is always the constructor `Function` for classes decorated with `@Entity()`. The cast is safe in this context; passing a string to `getAuditableOptions` would return `undefined` and the subscriber would skip the event, which is the correct safe default.

### `event.updatedColumns` vs all entity columns

`event.updatedColumns` is the array of `ColumnMetadata` objects for columns that TypeORM actually wrote in this `UPDATE` statement. It is always a strict subset of the entity's columns. Iterating all columns would produce spurious `from/to` pairs where both values are identical — noise that inflates the `AuditLog` table and confuses consumers.

### `event.databaseEntity` for the `from` value

TypeORM fetches the pre-update snapshot and exposes it as `event.databaseEntity`. `event.entity` is the post-update state. Building the diff as `{ from: databaseEntity[prop], to: entity[prop] }` gives a correct before/after record. If `databaseEntity` is `undefined` (e.g. a bulk update that bypassed the entity load), `from` will be `undefined` — still better than an error.

### `void this.saveLog(...)` — fire-and-forget

TypeORM calls `afterInsert`, `afterUpdate`, and `afterRemove` synchronously and does not await their return values. Returning a `Promise` from these hooks has no effect — TypeORM cannot await it. The `void` keyword makes the intent explicit: we are deliberately not awaiting `saveLog`. Error handling must live inside `saveLog` itself.

**Never rethrow inside `saveLog`.** If the audit insert fails (database unavailable, constraint violation, etc.) and the exception propagates out of the fire-and-forget call through an unhandled rejection, Node may emit an `UnhandledPromiseRejectionWarning` and, in strict mode, terminate the process. The original business transaction has already committed at the time the `after*` hooks run; there is nothing to roll back.

### `getUserId()` always returns `'system'`

`AuditContextService.getUserId()` returns `this.als.getStore()?.userId ?? 'system'`. The interceptors set the store before `next.handle()` is called. Because `AsyncLocalStorage` propagates through the entire async call chain — including TypeORM's internal `Promise` chains — `getStore()` is always non-null inside a subscriber hook that was triggered by an operation originating within a request context. The `'system'` default only activates for operations executed outside any request context (e.g. seeding, migrations, admin scripts).

---

## Module registration

```ts
// audit/audit.module.ts
import { Global, Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuditContextService } from './audit-context.service';
import { AuditSubscriber } from './audit.subscriber';
import { AuditLog } from './entities/audit-log.entity';
import { EDataBases } from '../common/enums/databases.enum';

@Global()
@Module({
  imports: [TypeOrmModule.forFeature([AuditLog], EDataBases.main)],
  providers: [AuditContextService, AuditSubscriber],
  exports: [AuditContextService],
})
export class AuditModule {}
```

`AuditSubscriber` is a provider, not listed in `exports`. Nothing outside `AuditModule` needs to inject the subscriber directly — it self-registers onto the data source in its constructor.
