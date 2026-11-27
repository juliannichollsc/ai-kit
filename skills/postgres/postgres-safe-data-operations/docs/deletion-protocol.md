# Deletion Protocol — Inventory, Approval, One Transaction

Applies to any request to delete, purge, reset or clean data in a non-local
database, whether it comes from a person or is proposed by an agent. The two
steps are never collapsed into one, even when the request says "just delete it".

## Step 0 — Define the scope precisely

Write the scope as a predicate before touching SQL:

> "All orders of kind `trial` created before 2026-01-01, plus everything that
> depends on them. Customers, catalogs, users and settings are kept."

- Scope by a **discriminator column** (kind, tenant, product, source), not by a
  hand-picked ID list, unless the list itself is the agreed scope.
- List the tables that are **kept** explicitly (catalogs, configuration,
  reference data, users). Deleting users or shared reference data is always a
  separate, explicit request.
- Shared rows (a customer with orders of several kinds) stay if anything outside
  the scope still references them.

## Step 1 — Inventory (read-only)

Map the dependency graph first:

```sql
SELECT conrelid::regclass  AS child_table,
       confrelid::regclass AS parent_table,
       conname,
       confdeltype         AS on_delete   -- a=no action, r=restrict, c=cascade, n=set null
FROM pg_constraint
WHERE contype = 'f'
  AND confrelid::regclass::text IN ('orders', 'order_items', 'ledger_entries')
ORDER BY parent_table, child_table;
```

Then count per table, using a scope CTE so every count uses the same predicate:

```sql
WITH scope AS (
  SELECT id FROM orders
  WHERE kind = 'trial' AND created_at < '2026-01-01'
)
SELECT 'payout_allocations' AS tbl, count(*) FROM payout_allocations
  WHERE ledger_entry_id IN (SELECT id FROM ledger_entries WHERE order_id IN (SELECT id FROM scope))
UNION ALL SELECT 'ledger_entries', count(*) FROM ledger_entries WHERE order_id IN (SELECT id FROM scope)
UNION ALL SELECT 'review_queue',   count(*) FROM review_queue   WHERE order_id IN (SELECT id FROM scope)
UNION ALL SELECT 'order_items',    count(*) FROM order_items    WHERE order_id IN (SELECT id FROM scope)
UNION ALL SELECT 'orders',         count(*) FROM scope;
```

Present the result as a table with a total, plus the list of kept tables.
**Stop here.**

## Step 2 — Explicit approval

Wait for an explicit "yes, delete this scope". If anything is ambiguous —
test vs real records, include inbox/ingestion history or not, aggregated rows
(payouts) that mix in-scope and out-of-scope data — ask before continuing.

On production, re-run the inventory immediately before executing: live traffic
may have changed the numbers since approval. If they changed materially, re-confirm.

## Step 3 — Execute in one FK-safe transaction

Delete children before parents. Snapshot the scope first so it cannot drift
during the transaction.

```sql
BEGIN;
SET LOCAL lock_timeout = '5s';
SET LOCAL statement_timeout = '5min';

CREATE TEMP TABLE del_orders ON COMMIT DROP AS
SELECT id FROM orders WHERE kind = 'trial' AND created_at < '2026-01-01';

CREATE TEMP TABLE del_ledger ON COMMIT DROP AS
SELECT id FROM ledger_entries WHERE order_id IN (SELECT id FROM del_orders);

DELETE FROM payout_allocations WHERE ledger_entry_id IN (SELECT id FROM del_ledger);
DELETE FROM ledger_entries     WHERE id       IN (SELECT id FROM del_ledger);
DELETE FROM review_queue       WHERE order_id IN (SELECT id FROM del_orders);
DELETE FROM order_items        WHERE order_id IN (SELECT id FROM del_orders);
DELETE FROM orders             WHERE id       IN (SELECT id FROM del_orders);

-- Verification inside the transaction: must all be zero
SELECT (SELECT count(*) FROM orders WHERE kind = 'trial' AND created_at < '2026-01-01') AS orders_left,
       (SELECT count(*) FROM ledger_entries WHERE order_id IN (SELECT id FROM del_orders)) AS ledger_left;

COMMIT;   -- only if the verification returned zeros; otherwise ROLLBACK
```

From a script, capture before/after counts per table, `rollback()` on any
exception, and print a final per-table report.

## Aggregates that mix scopes

If a derived table aggregates in-scope and out-of-scope rows (e.g. a payout
built from several orders), do not delete it blindly. Either recompute it with
the system's own job after the delete, or exclude it and report it to the owner.

## Avoid

- `TRUNCATE … CASCADE` on shared environments — it follows every FK and empties
  tables you did not inventory.
- Relying on `ON DELETE CASCADE` without having counted what it will remove.
- Deleting in several separate transactions; a failure halfway leaves orphans.
- Disabling triggers or FK checks to "make it work".

## Report

Finish with: scope predicate, per-table before/after counts, kept tables, and
any aggregates that need recomputation.
