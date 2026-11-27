---
name: raw-sql-patterns
description: Patterns for writing raw SQL queries in a NestJS + TypeORM + PostgreSQL API. Covers when to use repository.query() vs QueryBuilder, layer responsibilities (SQL snake_case → service camelCase mapping), LATERAL vs CTE tradeoffs, dynamic parameters, and column collision resolution. Use whenever writing or reviewing repository methods that use raw SQL.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Raw SQL Patterns — NestJS + TypeORM + PostgreSQL

Rules for writing maintainable, scalable raw SQL in repository classes. Applied when `repository.query()` or `DataSource.createQueryBuilder()` is used.

---

## When to use raw SQL vs QueryBuilder

| Use `createQueryBuilder` | Use `repository.query()` |
|---|---|
| Dynamic filters (optional WHERE conditions) | `LATERAL JOIN` required |
| Simple cross-entity joins with ORM relations defined | Correlated subquery in SELECT |
| DISTINCT, GROUP BY, ORDER BY on a single entity | CTEs with window functions |
| Named parameters needed | Cross-module joins without ORM relations |

**Rule:** prefer QueryBuilder for the dynamic filter logic; use raw SQL only when the SQL construct has no QueryBuilder equivalent.

---

## Layer responsibilities — non-negotiable

**Repository** executes SQL and returns raw snake_case rows. It never aliases columns to camelCase to satisfy TypeScript interfaces.

**Service** maps raw rows to the interface contract via a private `toXxxRow()` method.

```typescript
// ✅ Repository — SQL returns native snake_case
async findStatement(...): Promise<Record<string, any>[]> {
  return this.repository.query(`
    SELECT
      inv.inv_customer_id,
      usr_recipient.usr_name AS usr_recipient_name, -- alias only to resolve collision
      usr_customer.usr_name  AS usr_customer_name,  -- alias only to resolve collision
      inv.inv_period_start::text,
      oln.oln_discount_pct,
      oln.oln_total_amount
    FROM invoices inv
    ...
  `, params);
}

// ✅ Service — owns the mapping to the interface
private toStatementRow(raw: Record<string, any>): IStatementRow {
  return {
    billedToUserId:     raw.inv_customer_id,
    billedTo:           raw.usr_recipient_name,
    orderedBy:          raw.usr_customer_name,
    periodStart:        raw.inv_period_start,
    discountPct:        raw.oln_discount_pct,
    totalAmount:        raw.oln_total_amount,
  };
}

async getStatement(...): Promise<IStatementRow[]> {
  const rows = await this.repository.findStatement(...);
  return rows.map(this.toStatementRow.bind(this));
}
```

**Why:** if a field is renamed in `IStatementRow`, only `toStatementRow()` changes — not the SQL string. The SQL stays readable by any dev without TypeScript context.

---

## Column aliases — only for collision resolution

Only alias in SQL when two joined tables produce the same column name. Use a descriptive prefix that identifies the source table.

```sql
-- ✅ Alias only where collision exists
SELECT
  usr_recipient.usr_name AS usr_recipient_name,
  usr_customer.usr_name  AS usr_customer_name,
  inv.inv_customer_id,    -- no alias needed, unique name
  oln.oln_discount_pct    -- no alias needed, unique name
FROM invoices inv
INNER JOIN users usr_recipient ON usr_recipient.usr_id = inv.inv_customer_id
INNER JOIN users usr_customer  ON usr_customer.usr_id = ord.ord_customer_id

-- ❌ Aliasing everything to camelCase in SQL
SELECT
  inv.inv_customer_id        AS "billedToUserId",
  usr_recipient.usr_name AS "billedTo",
  oln.oln_discount_pct AS "discountPct"
```

---

## Dynamic parameters — named params, never manual index

When mixing dynamic filters with raw SQL, use named placeholders instead of `$1`/`$2` with a manual `idx++` counter — the counter is easy to desynchronize.

```typescript
// ✅ Named params via QueryBuilder dynamic filters + raw SQL base
const qb = this.dataSource.createQueryBuilder()
  .select(/* raw SQL base */)
  .from(Invoice, 'i');

if (status) qb.andWhere('i.inv_status = :status', { status: status.trim() });
if (idUser != null) qb.andWhere('i.inv_customer_id = :idUser', { idUser });

// ✅ If pure repository.query() is unavoidable, build params array by push() — never hardcode index
const params: unknown[] = [];
const conditions: string[] = [];

if (status) {
  conditions.push(`i.inv_status = $${params.push(status.trim())}`);  // push() returns new length = correct index
}
if (idUser != null) {
  conditions.push(`i.inv_customer_id = $${params.push(idUser)}`);
}

// ❌ Manual idx++ — fragile, breaks silently when conditions are reordered
let idx = 1;
if (status)  conditions.push(`i.inv_status = $${idx++}`);
if (idUser)  conditions.push(`i.inv_customer_id = $${idx++}`);
```

---

## LATERAL vs CTE — choose based on dataset size

### LATERAL JOIN (current pattern — preferred for large tables)

```sql
LEFT JOIN LATERAL (
  SELECT ol.oln_type
  FROM order_lines ol
  WHERE ol.oln_invoice_id = i.inv_id   -- references outer row
  ORDER BY ol.oln_created_at DESC NULLS LAST, ol.oln_id DESC
  LIMIT 1
) latest_line ON TRUE
```

- Executes subquery **only for rows that pass the outer WHERE**
- More efficient when the result set is filtered (few invoices selected)
- Requires PostgreSQL knowledge — not TypeORM-native
- **Use when:** `order_lines` is large and the query is filtered by user/period

### CTE + ROW_NUMBER() (TypeORM-compatible alternative)

```typescript
qb.addCommonTableExpression(
  `
  SELECT
    ol.oln_invoice_id,
    ol.oln_type,
    ROW_NUMBER() OVER (
      PARTITION BY ol.oln_invoice_id
      ORDER BY ol.oln_created_at DESC NULLS LAST, ol.oln_id DESC
    ) AS rn
  FROM order_lines ol
  `,
  'ranked_lines',
)
.leftJoin('ranked_lines', 'rl', 'rl.oln_invoice_id = i.inv_id AND rl.rn = 1')
```

- Full scan of `order_lines` regardless of outer filters
- TypeORM-idiomatic, dynamic filters use safe named params
- Dev without PostgreSQL expertise can read and maintain it
- **Use when:** team TypeORM fluency > SQL fluency, or the table is small/medium

| | LATERAL | CTE + ROW_NUMBER |
|---|---|---|
| DB performance (large table + filter) | Better | Worse — full scan always |
| TypeORM compatibility | Raw SQL only | Native QueryBuilder |
| Readability for SQL devs | High | Medium |
| Readability for TypeORM devs | Low | High |
| Onboarding cost | Higher | Lower |

**Decision rule:** if `order_lines` grows beyond ~500k rows and the endpoint is called frequently with filters, use `LATERAL`. Otherwise prefer CTE for team maintainability.

---

## Cross-module joins without ORM relations

When joining tables from different modules (e.g. `invoices` joining `order_lines`, `category_tree_snapshots`, `users`), the `Repository<T>` QueryBuilder is constrained to the entity's declared relations. Use `DataSource.createQueryBuilder()` instead.

```typescript
// ✅ DataSource — can join any entity without declared ORM relations
constructor(
  @InjectDataSource(EDataBases.primary)
  private readonly dataSource: DataSource,
) {}

const qb = this.dataSource
  .createQueryBuilder()
  .from(Invoice, 'i')
  .innerJoin(User, 'u', 'u.usr_id = i.inv_customer_id')
  .innerJoin(OrderLine, 'ol', 'ol.oln_invoice_id = i.inv_id');

// ❌ repository.createQueryBuilder() — only works for declared entity relations
this.repository.createQueryBuilder('i').innerJoin('i.orderLines', 'ol');
// ^ requires @OneToMany on Invoice entity — cross-module coupling
```

---

## Checklist before committing a raw SQL method

- [ ] SQL returns snake_case — no camelCase aliases except for collision resolution
- [ ] Collision aliases use table-prefix format: `usr_recipient_name`, not `"billedTo"`
- [ ] Service has a `toXxxRow()` private method that owns the interface mapping
- [ ] Dynamic params use `params.push()` index pattern or QueryBuilder named params — no manual `idx++`
- [ ] If `LATERAL` is used: document in a comment why CTE was not chosen (performance reason)
- [ ] If CTE is used: document in a comment the expected table size that justifies the full scan
