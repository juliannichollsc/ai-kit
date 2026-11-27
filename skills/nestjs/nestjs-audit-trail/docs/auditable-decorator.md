# @Auditable Decorator + Reflect.metadata

## Purpose

`@Auditable` is a class decorator applied to TypeORM `@Entity()` classes. It stores audit configuration as `Reflect` metadata on the entity constructor so the TypeORM subscriber can later read it — without importing the entity directly or maintaining a runtime registry.

## Symbol key

```ts
// audit/auditable.decorator.ts
export const AUDITABLE_METADATA_KEY = Symbol('AUDITABLE_METADATA_KEY');
```

**Why `Symbol` instead of a string?**

- A `Symbol` is always unique in memory. No other package (TypeORM, `class-transformer`, `@nestjs/swagger`) can accidentally produce the same key.
- String-based keys are global and collision-prone: `'audit:options'` could be defined elsewhere in the module graph.
- The metadata is internal to `AuditModule` — it is never serialized, never sent over the wire, never read outside the subscriber. `Symbol` enforces that boundary.

## Options interface

```ts
export interface AuditableOptions {
  exclude?: string[]; // property names of columns to omit from the stored diff
}
```

`exclude` lists entity property names (not database column names) that must never appear in the `AuditLog.diff` payload — typically credentials or tokens:

```ts
exclude: ['passwordHash', 'refreshToken', 'secretKey']
```

Exclusion is applied at decoration time so the subscriber does not need to know which columns are sensitive. It does not need to be updated if the entity gains new sensitive fields, because those fields are declared excluded on the entity itself.

## Decorator implementation

```ts
export function Auditable(options: AuditableOptions = {}): ClassDecorator {
  return (target) => {
    Reflect.defineMetadata(AUDITABLE_METADATA_KEY, options, target);
  };
}
```

- `target` inside a `ClassDecorator` is the **constructor function** of the decorated class — e.g. the `User` function, not an instance.
- `Reflect.defineMetadata(key, value, target)` attaches `options` to that constructor. This survives the full module lifecycle; the constructor is never garbage-collected while the app is running.
- Calling `Auditable()` with no argument defaults to `{}` — the entity is auditable with no exclusions.

## Options reader helper

```ts
export function getAuditableOptions(target: Function): AuditableOptions | undefined {
  return Reflect.getMetadata(AUDITABLE_METADATA_KEY, target);
}
```

Returns `undefined` when the class was not decorated with `@Auditable`. The subscriber uses this as the gate: if `undefined`, skip all audit logic for that event.

**Important:** pass the constructor, not an instance. In TypeORM subscriber events, `event.metadata.target` is already the constructor:

```ts
// Inside the subscriber:
const options = getAuditableOptions(event.metadata.target as Function);
if (!options) return; // entity is not audited
```

## Usage on entities

```ts
import { Auditable } from '../audit/auditable.decorator';

@Auditable({ exclude: ['passwordHash', 'refreshToken'] })
@Entity()
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  email: string;

  @Column({ select: false })
  passwordHash: string;

  @Column({ select: false, nullable: true })
  refreshToken: string;

  @Column()
  name: string;
}
```

Decorator order does not matter for functionality — `@Auditable` and `@Entity` write to separate metadata keys and do not interact.

## Where NOT to apply `@Auditable`

| Target | Reason |
|---|---|
| NestJS modules | `@Module()` metadata is managed by the DI container; attaching audit metadata to a module class is meaningless — the subscriber will never see it |
| Controllers | Controllers are not TypeORM entities; they have no `EntityMetadata`, so `event.metadata.target` will never point to one |
| DTOs | DTOs are not persisted; no ORM event is ever fired for them |
| Non-entity services | Same as DTOs — no ORM lifecycle |

## Module setup

```ts
// audit/audit.module.ts
import { Global, Module } from '@nestjs/common';
import { AuditContextService } from './audit-context.service';
import { AuditSubscriber } from './audit.subscriber';

@Global()
@Module({
  providers: [AuditContextService, AuditSubscriber],
  exports: [AuditContextService],
})
export class AuditModule {}
```

`@Global()` ensures `AuditContextService` is available everywhere without re-importing `AuditModule` in each feature module. Import `AuditModule` exactly once, in `AppModule`.

## Reflect.metadata prerequisite

`Reflect.defineMetadata` requires the `reflect-metadata` polyfill. In a standard NestJS project this is already imported at the top of `main.ts`:

```ts
import 'reflect-metadata';
```

If missing, `Reflect.defineMetadata` will be `undefined` at runtime and `@Auditable` will silently do nothing.
