# Lock Diagnosis — A Statement Hangs

Symptom: an `UPDATE`/`DELETE`/`ALTER` never finishes, or a script exits by
`timeout` (exit code 124). Ninety percent of the time another session holds a
lock on the same rows or table — usually an **idle in transaction** session left
behind by a killed script or a SQL client without `COMMIT`.

## 1. See who is there and who blocks whom (read-only)

```sql
SELECT pid,
       usename,
       application_name,
       client_addr,
       state,
       round(extract(epoch FROM now() - xact_start))   AS xact_age_s,
       round(extract(epoch FROM now() - state_change)) AS state_age_s,
       wait_event_type,
       wait_event,
       pg_blocking_pids(pid)                            AS blocked_by,
       left(regexp_replace(coalesce(query, ''), '\s+', ' ', 'g'), 100) AS last_query
FROM pg_stat_activity
WHERE datname = current_database()
  AND pid <> pg_backend_pid()
ORDER BY xact_start NULLS LAST;
```

How to read it:

- `blocked_by = {}` and `state = 'idle in transaction'` with a large `xact_age_s`
  → that is the **root holder**. Its `last_query` is the last statement it ran,
  not necessarily the one that took the lock.
- Rows with non-empty `blocked_by` are victims, including your hung statement.
- Chains happen: A blocks B, B blocks C. Fix A; the rest unblocks.

## 2. What locks are involved (optional)

```sql
SELECT l.pid, l.locktype, l.mode, l.granted, c.relname
FROM pg_locks l
LEFT JOIN pg_class c ON c.oid = l.relation
WHERE l.pid IN (<holder_pid>, <victim_pid>)
ORDER BY l.pid, l.granted DESC;
```

`AccessExclusiveLock` from a pending `ALTER TABLE` blocks even plain `SELECT`s —
which is why DDL should always run with `lock_timeout`.

## 3. Decide who the holder belongs to

| Holder | Action |
|---|---|
| Your own dead script / agent session (`application_name` matches) | Cancel or terminate it |
| A colleague's SQL client with uncommitted work | **Ask them** to `COMMIT` or `ROLLBACK`. Terminating loses their change |
| The application (pooled connection) | Investigate the code path; terminate only with the service owner's OK |
| A migration / maintenance job | Wait or coordinate; do not kill a migration midway |

## 4. Cancel before terminate

```sql
SELECT pg_cancel_backend(<pid>);     -- cancels the running statement, keeps the session
SELECT pg_terminate_backend(<pid>);  -- ends the session, rolls back its transaction
```

- `pg_cancel_backend` does nothing for an `idle in transaction` session (there is
  no running statement); you need `pg_terminate_backend` there.
- Termination rolls back **everything** that session did in its open transaction.
- After terminating, re-run the diagnosis query; confirm your statement proceeds.

## 5. Prevent it next time

Server/role defaults (set by the DBA, or per session):

```sql
ALTER ROLE app_adhoc SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE app_adhoc SET statement_timeout = '120s';
ALTER ROLE app_adhoc SET lock_timeout = '5s';
```

Client discipline:

- Reads in autocommit; writes in short transactions that end in `COMMIT`/`ROLLBACK`.
- `try/finally close()` around every connection.
- Never Ctrl-C a write script and immediately re-run it; diagnose first.
- Do bulk writes in batches with a commit per batch instead of one huge transaction.
- GUI clients: disable "auto-begin transaction" for exploration, or commit/rollback
  before switching tasks.

## 6. Long-running but not blocked

If `blocked_by` is empty and `wait_event_type` is `IO` or null, the statement is
just slow (missing index, huge scan, bloated table):

```sql
EXPLAIN (ANALYZE false) <your statement>;    -- plan only, does not execute
```

Check for a sequential scan on a large table in a `WHERE`/`JOIN` that should be
indexed, and for an `UPDATE`/`DELETE` that cascades to un-indexed FK columns —
every FK column on the child side should have an index.
