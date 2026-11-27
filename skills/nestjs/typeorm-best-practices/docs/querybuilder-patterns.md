# QueryBuilder Patterns

## Property names vs. column names — the critical boundary

In QueryBuilder, `alias.propertyName` (TypeScript entity property) IS translated to the DB column by TypeORM **when used as the full first argument** of `.select()`, `.addSelect()`, `.where()`, `.orderBy()`, etc.

Raw SQL **expressions** inside those strings (anything inside `COALESCE(...)`, `CASE WHEN ...`, arithmetic, etc.) are **never translated** — they must use the actual DB column name (snake_case).

```typescript
// WRONG — TypeORM does NOT translate inside raw SQL expressions
.addSelect("COALESCE(u.usrName, t.contactEmail)", 'personDisplay')

// CORRECT — use DB column names inside raw SQL expressions
.addSelect("COALESCE(u.usr_name, t.contact_email)", 'personDisplay')

// OK — alias.property as the full first arg IS translated
.addSelect('t.tckId', 'id')
.where('t.tckStatus = :status', { status })
```

Mental model: if the string contains any SQL operator, function, or keyword — use column names. If it's purely `alias.property`, TypeORM translates it.

---

## Cross-entity joins (no @Relation declared)

Joining an entity that has no `@ManyToOne`/`@OneToMany` declared (e.g. joining by email) requires:

1. Pass the entity **class** as the first argument to `.leftJoin()`.
2. Register the joined entity in the module's `TypeOrmModule.forFeature([...])`.

```typescript
// tickets.module.ts — User must be in forFeature even though Ticket has no @Relation to User
TypeOrmModule.forFeature([Ticket, TicketType, User], EDataBases.primary)

// tickets.repository.ts
this.repository
  .createQueryBuilder('t')
  .leftJoin(User, 'u', 'u.usr_email = t.contact_email') // entity class, not string
  .addSelect('u.usr_name', 'userName')
```

Omitting `forFeature` registration produces `EntityMetadataNotFoundError` at runtime.

---

## When to use raw SQL vs QueryBuilder

| Pattern | Use |
|---|---|
| Simple SELECT + equi-joins | QueryBuilder |
| GROUP BY / HAVING / dynamic WHERE | QueryBuilder |
| Cross-entity join (no @Relation) | QueryBuilder with entity class ref |
| Partial column projection | QueryBuilder `.select()`/`.addSelect()` |
| LATERAL JOIN | Raw SQL — QB has no LATERAL support |
| CTE (`WITH ... AS (...)`) | Raw SQL — QB has no CTE support |
| Complex correlated subquery | Raw SQL |

When raw SQL is required, keep it inside the repository method, never in the service.

---

## getRawMany projection

Use `.getRawMany<T>()` with an explicit interface type when selecting partial columns. The returned objects use the alias strings (second arg of `.addSelect()`), not property names.

```typescript
interface IUserRow { usrId: number; usrName: string; }

return this.repository
  .createQueryBuilder('u')
  .select('u.usrId', 'usrId')
  .addSelect('u.usrName', 'usrName')
  .orderBy('u.usrName', 'ASC')
  .getRawMany<IUserRow>();
```

---

## Safe parameterisation

Never interpolate user input into QB strings. Use named placeholders.

```typescript
// Bad — SQL injection risk
.where(`c.nombre = '${nombre}'`)

// Good
.where('c.nombre = :nombre', { nombre })
```

---

## Optional numeric parameter guards in raw SQL

Use `!= null` (not falsy `if (value)`) when deciding whether to add a filter. `0` is falsy but is a valid ID.

```typescript
// WRONG — silently skips id = 0
if (idCustomer) params.push(idCustomer);

// CORRECT
if (idCustomer != null) {
  conditions.push(`rfd.rfd_customer_id = $${idx++}`);
  params.push(idCustomer);
}
```

---

## Typed params array for raw queries

When building a dynamic parameter array for `repository.query(sql, params)`, always type the array as `unknown[]`, never `any[]`.

```typescript
// WRONG
const params: any[] = [];

// CORRECT
const params: unknown[] = [];
```

`repository.query()` accepts `unknown[]` — using `any[]` disables TypeScript's type-checking on every element pushed into it.
