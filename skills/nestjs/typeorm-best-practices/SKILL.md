---
name: typeorm-best-practices
description: TypeORM best practices and patterns for NestJS APIs on PostgreSQL with named connections and the module repository pattern. Use this skill when writing, reviewing, or refactoring any TypeORM entity, repository, query, or migration work. Trigger whenever touching entities, repositories, QueryBuilder, transactions, joins, or DB-layer code.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# TypeORM Best Practices — NestJS + PostgreSQL

Project-specific rules for TypeORM 0.3.x on PostgreSQL 16, wired through NestJS `TypeOrmModule` with named connections.

## Detailed reference docs

| Topic | File |
|---|---|
| QueryBuilder patterns, raw SQL vs QB decision | `docs/querybuilder-patterns.md` |
| Error handling, NotFoundException, empty lists | `docs/error-handling-patterns.md` |
| Repository pattern, interfaces, projection types | `docs/repository-patterns.md` |
| Pitfalls table + pre-merge checklist | `docs/pitfalls-checklist.md` |

---

## Project constraints (non-negotiable)

- **Named connection is mandatory**: Every `TypeOrmModule.forFeature(...)`, `@InjectRepository(...)` must pass `EDataBases.primary` as the second argument. Omitting it silently uses the default connection and causes runtime failures.
- **Module repository pattern**: Services never inject `Repository<T>` directly. Each domain module has a repository class that centralises `@InjectRepository(Entity, EDataBases.primary)` and wraps TypeORM methods. See `docs/repository-patterns.md`.
- **Spanish identifiers**: Entity class names, column names, and relation names follow the existing Spanish naming convention. Match what the DB already has.
- **`synchronize` and `autoLoadEntities` are strings**: In `ModulesModule`, compared as `=== 'true'`. Follow the same pattern for new flags.
- **TypeORM logging only in dev**: `logging` must be gated on `ENVIRONMENT_MODE === 'dev'`.

---

## Entity design

### Column types — be explicit

```typescript
@Column({ type: 'decimal', precision: 10, scale: 4, nullable: true })
porcentaje: number;

@Column({ type: 'varchar', length: 255 })
nombre: string;

@Column({ type: 'timestamp without time zone', default: () => 'CURRENT_TIMESTAMP' })
fechaCreacion: Date;
```

### Relations — declare explicitly

```typescript
@ManyToOne(() => Contract, (contract) => contract.orders, { nullable: true })
@JoinColumn({ name: 'contract_id' })
contract: Contract;
```

Always use `@JoinColumn({ name: '<exact_db_column_name>' })` — never rely on TypeORM's inference.

---

## Transactions

```typescript
constructor(private readonly dataSource: DataSource) {}

async createWithRelated(dto: CreateDto): Promise<void> {
  await this.dataSource.transaction(async (manager) => {
    const order = manager.create(Order, { ...dto });
    await manager.save(order);
    const line = manager.create(OrderLine, { orderId: order.id });
    await manager.save(line);
  });
}
```

- Inject `DataSource`, not `EntityManager`.
- Use the `manager` inside the callback — never the module repository class (breaks transaction scope).
- Do not nest `dataSource.transaction` calls.

---

## Migrations

- Generate: `npx typeorm migration:generate -d src/data-source.ts migrations/<Name>`
- Run: `npx typeorm migration:run -d src/data-source.ts`
- `PG_SYNCHRONIZE` must be `'false'` in `env/prod.env`.
- Every migration must implement both `up` and `down`.
