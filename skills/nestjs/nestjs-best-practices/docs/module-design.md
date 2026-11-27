# Module Design

## Entity-only modules must not export `TypeOrmModule`

Some modules exist only to register an entity with TypeORM (no service, no repository, no controller). These are used so a QueryBuilder in another module can JOIN against that entity.

```typescript
// WRONG — exports TypeOrmModule, which leaks access to ALL registered repositories
@Module({
  imports: [TypeOrmModule.forFeature([Coupon], EDataBases.primary)],
  exports: [TypeOrmModule],
})
export class CouponsModule {}

// CORRECT — no exports; entity is registered for JOIN metadata only
@Module({
  imports: [TypeOrmModule.forFeature([Coupon], EDataBases.primary)],
})
export class CouponsModule {}
```

`exports: [TypeOrmModule]` exposes the entire module's repository token to any importing module. For entity-only modules (no `@InjectRepository` consumer), the export serves no purpose and violates encapsulation.

**When to add exports**: only if you create a dedicated repository class in the module and need another module to call it. In that case, export the repository class, not `TypeOrmModule`.

---

## Module structure — the canonical shape

Every domain module mirrors `src/modules/<domain>/` (pick one module as the reference implementation):

```
<domain>/
  <domain>.controller.ts     // HTTP layer + @ApiTags + Swagger decorators
  <domain>.service.ts        // Business logic, throws HttpExceptions
  <domain>.module.ts         // TypeOrmModule.forFeature + providers + exports
  repository/
    <domain>.repository.ts   // @InjectRepository wrapper, all DB access
  entities/
    <entity>.entity.ts       // @Entity class with column/relation decorators
  dto/
    create-<domain>.dto.ts
    get-<domain>.dto.ts
  interfaces/
    <domain>.interface.ts    // Row projection types (not DTOs, not entities)
```

Deviations are acceptable only when the domain has no HTTP exposure (e.g. `GeneralModule` sub-services) — document the reason in the module file.

---

## Provider wiring — services never inject Repository<T> directly

```typescript
// WRONG — bypasses the repository abstraction
@Injectable()
export class BalancesService {
  constructor(
    @InjectRepository(Balance, EDataBases.primary)
    private readonly repo: Repository<Balance>,
  ) {}
}

// CORRECT — service depends on the module's repository class
@Injectable()
export class BalancesService {
  constructor(private readonly balancesRepository: BalancesRepository) {}
}
```

This keeps TypeORM API changes contained to the repository layer and makes services testable with simple mock objects.

---

## Module exports — export services, not repositories

Modules that need to share functionality with other modules should export their **service**, not their repository:

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([Balance], EDataBases.primary)],
  providers: [BalancesService, BalancesRepository],
  controllers: [BalancesController],
  exports: [BalancesService],   // service — OK
  // exports: [BalancesRepository], // repository — avoid unless there is a specific need
})
export class BalancesModule {}
```

Exception: `GeneralModule` sub-modules (parametrica, endpoint) export their services because they have no controller and exist to be consumed by domain modules.

---

## File naming convention

Use kebab-case throughout. Avoid mixed-case filenames (`get-By-Id.dto.ts` → `get-by-id.dto.ts`). TypeScript compilation is case-insensitive on macOS/Windows but case-sensitive on Linux CI — wrong casing causes import failures in CI that are invisible locally.
