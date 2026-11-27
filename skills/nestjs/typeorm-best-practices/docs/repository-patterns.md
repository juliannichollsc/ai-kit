# Repository Patterns

## Module repository class shape

```typescript
@Injectable()
export class OrdersRepository {
  private readonly logger = new Logger(OrdersRepository.name);

  constructor(
    @InjectRepository(Order, EDataBases.primary)
    private readonly repository: Repository<Order>,
  ) {}

  async findById(id: number): Promise<Order | null> {
    try {
      return await this.repository.findOne({ where: { id } });
    } catch (error) {
      this.logger.error(`OrdersRepository->findById`, error);
      throw error;
    }
  }
}
```

Rules:
- `private readonly logger` — always per-class.
- `@InjectRepository(Entity, EDataBases.primary)` — always both arguments.
- Catch → log with `ClassName->methodName` tag → rethrow. No swallowing.
- Services call repository methods only — never TypeORM `Repository<T>` directly.

---

## Interface types for DB row projections

Use `interface` (not `type`) for types representing a DB row projection. Place in the module's `interfaces/` folder.

```typescript
// src/modules/audit/interfaces/audit.interface.ts
export interface IAuditListRow {
  id: number;
  contractNumber: string;
  personDisplay: string;
  errorReason: string;
  status: string;
  typeId: number | null;
  typeName: string | null;
}
```

- Prefix with `I` to distinguish from entity classes and DTOs.
- Import in the repository (as return type) and the service (for mapping). Never in controllers.
- DTOs are for HTTP input/output; interfaces are for internal DB row shapes.

---

## The cast boundary — prefer returning the entity type

When a repository method uses `.find()` with `relations:` and `select:`, TypeORM returns `Entity[]`. If the consuming service only needs a subset of fields (all of which are on the entity's relations), **prefer returning `Entity[]` directly** rather than casting to a projection interface.

```typescript
// PREFERRED — no cast needed; entity has all the relations loaded
async findByCustomer(idCustomer: number, filter: FilterDto): Promise<Balance[]> {
  const rows = await this.repository.find({ select: {...}, relations: {...}, where: {...} });
  return rows; // Balance[] — TypeORM's actual type
}
```

Use `as unknown as IFooRow[]` only when the repository uses `getRawMany()` or a raw query that returns plain objects, not entity instances.

```typescript
// RAW QUERY — cast is acceptable because getRawMany returns plain objects
return this.repository
  .createQueryBuilder('g')
  .select(...)
  .getRawMany<IFooRow>(); // typed directly, no cast needed

// Or for repository.query():
const rows = await this.repository.query(sql, params);
return rows as IFooRow[]; // single cast, acceptable
```

The double cast `as unknown as T[]` applied to an entity array (`find()` result) is always avoidable — change the return type to `Entity[]` instead.

---

## Module wiring

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([Order], EDataBases.primary)],
  providers: [OrdersService, OrdersRepository],
  controllers: [OrdersController],
  exports: [OrdersService],
})
export class OrdersModule {}
```

When using a QB join with an entity from another module (e.g. joining `User` in `AuditsRepository`), add that entity to `forFeature` in the current module even if it belongs to another domain.

**Entity-only modules** (no service, no repository) exist only to register an entity for QB metadata. They must NOT export `TypeOrmModule`:

```typescript
// WRONG — leaks all registered repositories to importers
@Module({
  imports: [TypeOrmModule.forFeature([Coupon], EDataBases.primary)],
  exports: [TypeOrmModule],
})

// CORRECT — no exports
@Module({
  imports: [TypeOrmModule.forFeature([Coupon], EDataBases.primary)],
})
export class CouponsModule {}
```

---

## Dedicated query methods over generic `findAll(options?)`

Avoid generic `findAll(options?: FindManyOptions<T>)` — it leaks TypeORM internals into callers. Prefer dedicated methods with explicit signatures:

```typescript
// Bad — caller constructs TypeORM options, bypassing the repository abstraction
async findAll(options?: FindManyOptions<User>): Promise<User[]>

// Good — caller gets only what the service needs
async findAllProjected(): Promise<IUserRow[]>
async findByCustomer(id: number, filter: { typeId?: number; status?: string }): Promise<IBalanceDetailRow[]>
```

This keeps the DB layer encapsulated and makes the method's contract clear.

---

## N+1 prevention

Load relations at query time. Don't access relations on entities returned without eager loading.

```typescript
// Bad — triggers a separate query per related entity
const items = await this.repository.find();
items.map(i => i.contract.nombre); // N extra queries

// Good
const items = await this.repository.find({
  relations: { contract: true },
  where: { activo: true },
});
```

For paginated lists with a count, prefer:

```typescript
const [data, total] = await this.repository.findAndCount({
  where: filters,
  take: limit,
  skip: offset,
  order: { fechaCreacion: 'DESC' },
});
```
