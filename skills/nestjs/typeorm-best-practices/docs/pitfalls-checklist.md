# Common Pitfalls & Pre-merge Checklist

## Common pitfalls

| Pitfall | Rule |
|---|---|
| Forgetting the connection name | Always pass `EDataBases.primary` as the 2nd argument to `forFeature` and `@InjectRepository` |
| TypeScript property names inside raw SQL expressions | Use DB column names (snake_case) inside `COALESCE()`, `CASE WHEN`, etc. — see `./querybuilder-patterns.md` |
| Cross-entity QB join without `forFeature` | Register all joined entities in the module's `TypeOrmModule.forFeature` |
| `NotFoundException` inside `try` block | Throw business exceptions outside try/catch — see `./error-handling-patterns.md` |
| Empty list returning 404 | Filtered lists with no results → return `[]` with 200; 404 only for single-resource lookups (or documented exception) |
| Falsy check on optional numeric param | Use `!= null`, not `if (value)` |
| `type` alias for row projection types | Use `interface` and put in `interfaces/` folder |
| `as unknown as Entity[]` cast on `.find()` result | Change return type to `Entity[]` instead — the entity has the loaded relations; see `./repository-patterns.md` |
| `as unknown as T[]` in service | Cast only in repository; service receives correctly typed return |
| `ConflictException` logged before check | Check expected exceptions before `logger.error` in write paths |
| Generic `findAll(options?)` in repository | Use dedicated methods with explicit signatures |
| Accessing relations not loaded in query | Load relations at query time with `relations:` or QB join |
| Calling repo methods inside `dataSource.transaction` | Use the transaction `manager` directly inside the callback |
| `synchronize: true` in prod env | Only `'false'` in `env/prod.env`; validate at boot via Joi |
| Raw string concatenation in query params | Use QueryBuilder named parameters exclusively |
| `params: any[]` in raw query builder | Use `params: unknown[]` — `repository.query()` accepts `unknown[]` |
| Entity-only module exporting `TypeOrmModule` | Remove `exports: [TypeOrmModule]`; entity is registered for QB metadata only |

---

## Pre-merge checklist

### Connection & wiring
- [ ] All `@InjectRepository` calls include `EDataBases.primary`
- [ ] All `forFeature` calls include `EDataBases.primary`
- [ ] Cross-entity QB joins: joined entity registered in `forFeature`

### Queries
- [ ] Raw SQL expressions use DB column names (snake_case), not TS property names
- [ ] No raw string interpolation in query parameters (use named params)
- [ ] Optional numeric params guarded with `!= null`
- [ ] Relations used in response are loaded in the query (no N+1)

### Error handling
- [ ] `NotFoundException` thrown outside `try` block
- [ ] Empty list returns `[]` (200), not `NotFoundException` (404)
- [ ] Write-path catch: specific exceptions checked before `logger.error`
- [ ] Repository methods log before rethrowing

### Types & structure
- [ ] Row projections typed as `interface` (not `type`) in `interfaces/` folder
- [ ] `.find()` return typed as `Entity[]` — no double cast `as unknown as Interface[]`
- [ ] `as unknown as T[]` only for raw queries (`getRawMany`/`repository.query`) — never on `.find()` results
- [ ] Raw query param arrays typed `unknown[]`, not `any[]`
- [ ] Repository methods have dedicated signatures (not generic `findAll(options?)`)
- [ ] Entity-only modules have no `exports` array

### Config & environment
- [ ] `env/prod.env` keeps `PG_SYNCHRONIZE=false`
- [ ] TypeORM `logging` gated on `ENVIRONMENT_MODE === 'dev'`
- [ ] Column types match existing DB schema
- [ ] Transactions used where multiple writes must be atomic
