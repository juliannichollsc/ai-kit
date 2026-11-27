---
name: postgres-schema-migrations
description: >
  Production PostgreSQL schema change discipline: expand/contract for large model
  refactors (new schema, idempotent backfill, dual-write, reader-by-reader cutover,
  baseline oracle validation, drop legacy last), lock-safe DDL, a single source of
  truth for migrations (Alembic or dated SQL), runbooks, and table conventions
  (own surrogate PK, audit timestamps). Use when writing a migration, adding a
  table or column, refactoring a data model, or preparing a production DB change.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# PostgreSQL Schema Migrations

A migration is a deployment. It needs the same rigor as code: reviewed,
repeatable, reversible, rehearsed on realistic data.

## Reference docs

| Topic | Read |
|---|---|
| Multi-phase model refactor without downtime or regressions | `docs/expand-contract.md` |
| Step-by-step runbook to execute a change on a shared environment | `docs/runbook-template.md` |
| PKs, FKs, audit columns, naming for every new table | `docs/table-conventions.md` |

## 1. One source of truth

Pick one and write it down in the repo README:

| Option | Good for | Watch out for |
|---|---|---|
| Migration tool (Alembic, Flyway, TypeORM, Prisma) | Ordered, tracked, reproducible from zero | Autogenerate misses triggers, functions, data fixes — review every file |
| Dated SQL files (`db/changes/2026-01-15-add-order-notes.sql`) | Functions, triggers, data backfills, DBA review | Nothing records what ran where unless you build it |

If you end up with both (common: the tool for tables, SQL for stored procedures),
record every applied SQL file in a table so "did this run in staging?" is a query,
not a memory:

```sql
CREATE TABLE IF NOT EXISTS schema_change_log (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  script_name TEXT NOT NULL UNIQUE,
  checksum    TEXT NOT NULL,
  applied_by  TEXT NOT NULL DEFAULT current_user,
  applied_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Never let the application create tables at runtime (`metadata.create_all()`,
`synchronize: true`) outside local development. It hides drift, runs on every
cold start, and cannot express renames or data moves.

## 2. Every script is idempotent

Re-running a script after a partial failure must be safe:

```sql
CREATE TABLE IF NOT EXISTS order_notes (...);
ALTER TABLE orders ADD COLUMN IF NOT EXISTS notes_count INTEGER;
CREATE INDEX CONCURRENTLY IF NOT EXISTS ix_orders_customer ON orders (customer_id);
CREATE OR REPLACE FUNCTION fn_touch_updated_at() RETURNS trigger ...;
INSERT INTO order_statuses (code, label) VALUES ('ON_HOLD','On hold')
  ON CONFLICT (code) DO NOTHING;
```

Wrap multi-statement data changes in `BEGIN; … COMMIT;` and run with
`psql -v ON_ERROR_STOP=1` so the first error aborts instead of continuing.
(`CREATE INDEX CONCURRENTLY` cannot run inside a transaction block — put it in
its own script.)

## 3. Lock-safe DDL on hot tables

| Change | Safe way |
|---|---|
| Add index | `CREATE INDEX CONCURRENTLY` (separate script, no txn) |
| Add column | Nullable, no volatile default; PG 11+ makes constant defaults instant |
| Make column NOT NULL | Backfill in batches → `ADD CONSTRAINT … CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL` (PG 12+ uses the validated check, no full scan) → drop the check |
| Add FK | `ADD CONSTRAINT … NOT VALID` then `VALIDATE CONSTRAINT` |
| Change column type | New column + backfill + dual-write + swap; never `ALTER TYPE` on a big table in place |
| Rename table/column used by running code | Expand/contract (view or dual names) — or a short coordinated freeze |

Always set a lock budget so a blocked DDL fails fast instead of queueing every
other query behind it:

```sql
SET lock_timeout = '5s';
SET statement_timeout = '15min';
```

Batch backfills by primary key ranges (e.g. 5–10k rows per transaction) with a
short pause; one giant `UPDATE` bloats the table and holds locks for minutes.

## 4. Big refactors: expand → migrate → contract

Never "big bang" a model change. Phases (details in `docs/expand-contract.md`):

1. **Baseline** — capture the outputs that must not change (an oracle).
2. **Expand** — create the new schema alongside the old one.
3. **Backfill** — idempotent copy old → new, re-runnable.
4. **Dual-write** — writers write both models in the same transaction.
5. **Migrate readers** — one at a time, each validated against the baseline.
6. **Contract** — stop dual-write, repoint FKs, drop legacy objects last.

Each phase is independently deployable and reversible until step 6.

## 5. Promote scripts, not dumps

Environments are migrated by running the **same validated scripts** in order,
never by migrating a copy locally and restoring it over a shared environment —
that silently discards everything written there during the window.

Rehearse on a restored backup of the target environment at least once,
end-to-end, before running it for real.

## 6. Keep code, ORM models and docs in sync

A schema change touches more than SQL:

- ORM models in **every** service that maps the table (several services sharing
  one DB is common — grep for the table name).
- Stored procedures and triggers that read the changed columns.
- Test fixtures / schema dumps used by integration tests (regenerate them).
- READMEs and data-model docs describing the table.

## Checklist

- [ ] One documented source of truth; applied SQL scripts are recorded
- [ ] Scripts idempotent; run with `ON_ERROR_STOP=1`; transactions where allowed
- [ ] `lock_timeout` set; indexes `CONCURRENTLY`; NOT NULL / FK via `NOT VALID` + `VALIDATE`
- [ ] Backfills batched and re-runnable
- [ ] Large refactors follow expand/contract with a captured baseline
- [ ] Rehearsed on a restored backup; runbook written (`docs/runbook-template.md`)
- [ ] New tables follow `docs/table-conventions.md`
- [ ] ORM models, procedures, test fixtures and docs updated in the same change
