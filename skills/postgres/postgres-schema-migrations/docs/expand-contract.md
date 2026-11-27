# Expand / Contract for Large Model Refactors

Use when replacing a core table or splitting one model into several (e.g. a
single `orders` table becoming a generic `orders` spine plus typed
`order_details_<kind>` extensions). Guiding rule: **the current behavior never
stops working**, and every phase can be rolled back by pointing readers back.

## Phase 0 — Design and baseline (blocking)

- Write an ADR: context, decision, alternatives rejected, consequences.
- Draw the target ER model; list every table, FK, procedure, trigger, view and
  service that reads or writes the affected tables.
- **Capture the baseline oracle**: the business outputs that must be identical
  after the migration, for a known period and dataset.

```sql
CREATE TABLE baseline_payouts_2026_01 AS
SELECT party_id, period_start, gross_amount, deductions, net_amount
FROM payouts
WHERE period_start BETWEEN '2026-01-01' AND '2026-01-31';
```

Store baselines in a dedicated schema (`migration_baseline`) and drop them after
the contract phase.

Rollback: nothing to roll back.

## Phase 1 — Expand + backfill + dual-write

1. Create new tables, columns and seeds (idempotent DDL).
2. Backfill old → new with an idempotent script:

```sql
INSERT INTO order_spine (id, customer_id, kind, status, created_at)
SELECT o.id, o.customer_id, 'standard', o.status, o.created_at
FROM legacy_orders o
ON CONFLICT (id) DO NOTHING;     -- re-runnable

-- Preserving IDs 1:1 makes later FK repointing trivial.
SELECT setval(pg_get_serial_sequence('order_spine','id'),
              (SELECT max(id) FROM order_spine));
```

(If the new PK is `GENERATED ALWAYS AS IDENTITY`, insert with
`OVERRIDING SYSTEM VALUE` and reset the identity with
`ALTER TABLE … ALTER COLUMN id RESTART WITH <max+1>`.)

3. Writers write **both** models inside the same transaction/savepoint.
4. Validate: row counts, sums of money columns, and a spot-check of N entities
   compared field by field.

```sql
SELECT (SELECT count(*) FROM legacy_orders)  AS legacy,
       (SELECT count(*) FROM order_spine)    AS spine,
       (SELECT sum(total) FROM legacy_orders) AS legacy_total,
       (SELECT sum(total) FROM order_spine)   AS spine_total;
```

Rollback: readers still use the old model; ignore (or truncate) new tables.

## Phase 2..N — Migrate readers one at a time

For each reader (service, report, procedure):

1. Switch it to the new model behind a flag or in a dedicated release.
2. Run it on the baseline dataset; diff against the oracle:

```sql
SELECT coalesce(b.party_id, n.party_id) AS party_id, b.net_amount AS expected, n.net_amount AS actual
FROM migration_baseline.payouts_2026_01 b
FULL JOIN payouts n USING (party_id, period_start)
WHERE b.net_amount IS DISTINCT FROM n.net_amount;
```

3. Zero rows = accepted. Any difference blocks the phase until explained.

Stored procedures and triggers are readers too: version their previous
definition (keep the `CREATE OR REPLACE` of the old version in the repo) so
rollback is re-running that file.

Rollback per reader: point it back to the old model; dual-write kept it current.

## Final phase — Contract

Only after every reader is migrated and validated:

1. Stop dual-write (code release).
2. Repoint FKs from legacy tables to the new ones (`NOT VALID` + `VALIDATE`).
3. Move or copy display columns still needed by UIs.
4. Drop legacy views, procedures, then tables — **last**.
5. Renames of surviving tables go in the very last DB step, coordinated with
   the code release that uses the new names.

Before dropping: take a backup and keep it for the retention period agreed with
the data owner. After this phase rollback means restore, so do not start it
until the business signs off on the validated results.

## Sequencing with code releases

| Step | DB | Code |
|---|---|---|
| 1 | Expand + backfill | — |
| 2 | — | Release: dual-write |
| 3 | Backfill again (catch rows written before dual-write) | — |
| 4 | — | Release(s): readers on new model |
| 5 | — | Release: stop dual-write |
| 6 | Contract (FK repoint, drops, renames) | Release using final names |

Code must always be compatible with the schema **before and after** the DB step
that runs next to it. Never ship a release that requires a migration that has
not run yet in that environment.

## Common mistakes

- Converting old tables into views to "keep compatibility" — views over joins are
  not writable and break writers.
- Validating counts only; money columns and statuses drift silently.
- Running the contract phase in the same window as the expand phase.
- Forgetting a second consumer (a backend API, a report job) that reads the old
  table; grep every repository that connects to the database.
