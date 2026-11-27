# Table Conventions for Every New Table

Non-negotiable for new tables, regardless of how small or "temporary" the table
looks. Legacy tables that break these rules are legacy, not precedent.

## 1. Own surrogate primary key

```sql
CREATE TABLE order_shipping_details (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id    BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  carrier     TEXT,
  tracking_no TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_order_shipping_details_order UNIQUE (order_id)   -- keeps it 1:1
);
```

- **Never use a foreign key as the primary key**, even for 1:1 detail tables.
  When the relationship later becomes 1:N (it often does), an FK-as-PK forces a
  table rebuild and breaks every consumer keyed on it.
- 1:1 → FK column + `UNIQUE`. 1:N → FK column + index.
- `BIGINT GENERATED ALWAYS AS IDENTITY` over `SERIAL`: standard SQL, owned by the
  column, and prevents accidental manual inserts (`OVERRIDING SYSTEM VALUE` when
  you really need it, e.g. backfills preserving IDs).
- Natural keys (external references, codes) get a `UNIQUE` constraint, not the PK.

## 2. Audit timestamps on every table

`created_at` and `updated_at`, both `NOT NULL DEFAULT now()`. Catalogs, logs and
pivot tables included — they are the first thing you need when debugging.

Keeping `updated_at` current — pick one per database and document it:

| Approach | Pros | Cons |
|---|---|---|
| Trigger | Correct for every writer (ORMs, SQL scripts, procedures) | One trigger per table |
| ORM `onupdate` / `@UpdateDateColumn` | No DB objects | Raw SQL and procedures silently skip it |

If several services or raw SQL scripts write the same DB, use the trigger:

```sql
CREATE OR REPLACE FUNCTION fn_touch_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END $$;

CREATE TRIGGER trg_order_shipping_details_touch
BEFORE UPDATE ON order_shipping_details
FOR EACH ROW EXECUTE FUNCTION fn_touch_updated_at();
```

Use `TIMESTAMPTZ` unless the whole system has deliberately standardised on UTC
`TIMESTAMP`; mixing both in one database causes off-by-timezone bugs.

## 3. Naming

| Object | Convention | Example |
|---|---|---|
| Table | plural `snake_case` | `order_events_inbox` |
| PK | `id` (or `<prefix>_id` if the DB uses prefixes) | `id` |
| FK column | `<referenced_singular>_id` | `order_id` |
| Unique | `uq_<table>_<cols>` | `uq_orders_external_ref` |
| Check | `ck_<table>_<rule>` | `ck_orders_status` |
| Index | `ix_<table>_<cols>` | `ix_orders_customer_id` |
| FK constraint | `fk_<table>_<ref>` | `fk_orders_customers` |

### Optional column prefixes

Some databases prefix every column with a short table code (`ord_id`,
`ord_status`) to keep joins unambiguous in raw SQL. If the DB already does this,
follow it everywhere and map to clean names in the ORM:

```python
id     = Column("osd_id", BigInteger, key="id", primary_key=True)
status = Column("osd_status", Text, key="status", nullable=False)
```

```typescript
@PrimaryGeneratedColumn({ name: 'osd_id' }) id: number;
@Column({ name: 'osd_status' }) status: string;
```

Do not mix prefixed and unprefixed columns in the same database.

## 4. Status and type columns

- `TEXT` + `CHECK (status IN (...))`, or a lookup table with an FK when values
  carry attributes (label, ordering, flags) or are managed by operators.
- Mirror the allowed values in a code enum; one test asserts they match.

## 5. Money and quantities

- `NUMERIC(14,2)` for currency amounts; higher scale (`NUMERIC(18,8)`) for rates
  and unit prices. Never `REAL`/`DOUBLE PRECISION` for money.
- Store the currency code if more than one can ever exist.

## 6. Checklist for a new table

- [ ] Own identity PK; no FK-as-PK; 1:1 enforced with `UNIQUE`
- [ ] `created_at` + `updated_at` with a documented update mechanism
- [ ] Named constraints and indexes; FK columns indexed
- [ ] Status/type columns constrained
- [ ] Money as `NUMERIC`
- [ ] DDL in the migration source of truth; ORM models updated in every service
      that maps the table; data-model docs updated
