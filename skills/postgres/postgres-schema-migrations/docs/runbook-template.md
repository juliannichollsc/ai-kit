# Runbook Template — Executing a DB Change on a Shared Environment

Copy into `db/runbooks/<date>-<change>.md`, fill every `<...>`, and get it
reviewed before the window. A runbook is written so someone else could run it.

---

## <Change title> — <environment>

**Owner:** <name/role> · **Reviewer:** <name/role> · **Window:** <date, time, timezone>
**Related:** <ADR / spec / PR links>
**Rehearsed:** <date> on a restored backup of <environment> — <duration>, <result>

### Preconditions

- [ ] Scripts merged to the main branch at commit `<sha>`.
- [ ] Rehearsal completed end-to-end without manual intervention.
- [ ] Consumers notified; no batch jobs scheduled in the window.
- [ ] Connection variables set (values from the secret store, never pasted here):

```bash
export PGHOST=<host> PGPORT=<port> PGUSER=<user> PGDATABASE=<db>
export PGPASSWORD="$(aws secretsmanager get-secret-value --secret-id <secret> \
  --query SecretString --output text | jq -r .password)"
```

### Scripts, in order (do not reorder)

| # | File | Purpose | Transactional |
|---|---|---|---|
| 1 | `<date>-01-ddl.sql` | New tables / columns | yes |
| 2 | `<date>-02-backfill.sql` | Copy old → new, idempotent | yes |
| 3 | `<date>-03-indexes.sql` | `CREATE INDEX CONCURRENTLY` | no |
| 4 | `<date>-04-procedures.sql` | `CREATE OR REPLACE` functions | yes |

### 0. Freeze writes

Stop everything that writes to the affected tables:

```bash
# Disable the queue trigger and the schedule of the writers
aws lambda update-event-source-mapping --uuid <mapping-uuid> --no-enabled
aws scheduler update-schedule --name <schedule> --state DISABLED ...   # keep other args
```

Verify nothing is in flight:

```sql
SELECT pid, state, now() - xact_start AS age, left(query, 80)
FROM pg_stat_activity
WHERE datname = current_database() AND pid <> pg_backend_pid() AND state <> 'idle';
```

### 1. Backup (rollback point)

```bash
pg_dump -Fc -f "<db>-pre-<change>-$(date +%Y%m%d-%H%M).dump"
```

Store it in the agreed encrypted location. **Do not continue without it.**

### 2. Pre-change counts

```sql
SELECT (SELECT count(*) FROM <table_a>) AS a,
       (SELECT count(*) FROM <table_b>) AS b,
       (SELECT coalesce(sum(<money_col>),0) FROM <table_a>) AS a_total;
```

Record the numbers here: `a=<…>, b=<…>, a_total=<…>`.

### 3. Run the scripts

```bash
for f in <date>-01-ddl.sql <date>-02-backfill.sql <date>-03-indexes.sql <date>-04-procedures.sql; do
  echo "== $f =="
  psql -v ON_ERROR_STOP=1 -f "db/changes/$f" || { echo "FAILED at $f — STOP, go to Rollback"; break; }
done
```

Record each script in `schema_change_log` (or let the tool do it).

### 4. Post-change validation

- [ ] Same counts / totals as step 2 (or the documented expected delta).
- [ ] New objects exist: `\d <new_table>`, `\df <function>`.
- [ ] Smoke query of the main read path returns expected rows.
- [ ] Baseline diff (if applicable) returns zero rows.

### 5. Unfreeze

Re-enable mappings and schedules; watch logs and error metrics for 30 minutes.

### Rollback

Choose the lightest option that works:

1. **Script-level**: each transactional script rolled back on error — fix and
   re-run (scripts are idempotent).
2. **Object-level**: run `<date>-99-rollback.sql` (drops new objects, restores
   previous function definitions).
3. **Full restore** (last resort, loses writes since the backup):

```bash
pg_restore --clean --if-exists --no-owner -d "$PGDATABASE" "<backup-file>.dump"
```

Then unfreeze and announce.

### Log

| Time | Step | Result | Notes |
|---|---|---|---|
| | | | |
