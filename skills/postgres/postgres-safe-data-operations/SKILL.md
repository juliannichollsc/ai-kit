---
name: postgres-safe-data-operations
description: >
  Safe ad-hoc operations against shared PostgreSQL databases: connection hygiene
  for scripts and agents (timeouts, single attempt, always close, no idle
  transactions), diagnosing hung UPDATE/DELETE statements caused by locks, the
  mandatory inventory → approval → FK-safe transaction protocol for deleting
  data, production read-only by default, and reaching private RDS through SSM
  port forwarding. Use before running SQL by hand or from an AI agent against
  any non-local database, before any purge/cleanup request, or when a query hangs.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Safe Data Operations on PostgreSQL

Most data incidents are not bad SQL — they are a forgotten open transaction, a
delete with the wrong scope, or a retry loop that piled up locks. These rules
apply to humans and to AI agents running SQL on your behalf.

## Reference docs

| Topic | Read |
|---|---|
| A statement hangs: find the blocker, decide what to cancel | `docs/lock-diagnosis.md` |
| Deleting or purging data: the full two-step protocol with SQL | `docs/deletion-protocol.md` |

## 1. Environment rules

| Environment | Default | Writes allowed when |
|---|---|---|
| Local / ephemeral | read-write | always |
| Development / staging | read-write | the change is scoped and reversible |
| Production | **read-only** | explicit approval for this specific operation, in this session |

Approval is per operation. "You can write to prod" yesterday does not cover a
different delete today — data changes between runs because live traffic keeps
writing.

Use a read-only role for exploration (`default_transaction_read_only = on` on the
role) so a mistake fails instead of committing.

## 2. Connection hygiene (every script, every time)

```python
import psycopg2

conn = psycopg2.connect(
    host=host, port=port, dbname=db, user=user, password=password,  # from a secret store
    connect_timeout=6,
    keepalives=1, keepalives_idle=30, keepalives_interval=10, keepalives_count=5,
    options="-c statement_timeout=60000 -c idle_in_transaction_session_timeout=60000 "
            "-c lock_timeout=5000",
    application_name="adhoc-<ticket-or-purpose>",
)
try:
    conn.autocommit = True              # reads: no transaction left open
    with conn.cursor() as cur:
        cur.execute("SELECT count(*) FROM orders WHERE status = %s", ("cancelled",))
        print(cur.fetchone(), flush=True)
finally:
    conn.close()                        # always
```

For writes: `autocommit = False`, then `commit()` on success and `rollback()` in
`except`, both **before** `close()`.

Rules and why:

1. **Always close** in `finally`. A leaked connection with an open transaction
   holds row locks; every later UPDATE on those rows waits forever.
2. **One attempt, fail fast.** No `for i in range(6): sleep(4)` reconnect loops.
   Long-running commands get backgrounded by tooling, output is buffered, and it
   looks hung while it is retrying. Wrap the command: `timeout 30 python -u script.py`.
3. **Server-side timeouts** (`statement_timeout`, `lock_timeout`,
   `idle_in_transaction_session_timeout`) cap the damage even if the client dies.
4. **`application_name`** makes your session identifiable in `pg_stat_activity`.
5. **Unbuffered output** (`python -u`, `flush=True`) so progress is visible.
6. **Never kill a client mid-transaction and immediately re-run.** The dead
   session may still hold locks; diagnose first (`docs/lock-diagnosis.md`).
7. **ASCII-only console output** in scripts that may run on consoles with legacy
   code pages; a stray Unicode arrow can crash the script after the write but
   before the commit message.

## 3. Credentials

- Read them from the secret store at runtime (Secrets Manager / SSM / vault),
  never paste them into scripts, skills, READMEs, tickets or chat.
- A skill or runbook documents **how** to obtain credentials, never the values.
- If a credential ever lands in a repo or a doc: rotate first, then clean up.

## 4. Reaching a private database

Use SSM port forwarding through a bastion or any SSM-managed instance in the VPC
— no public endpoint, no SSH keys:

```bash
aws ssm start-session \
  --target <instance-id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<db-endpoint>"],"portNumber":["5432"],"localPortNumber":["<local-port>"]}'
```

Use a distinct local port per environment (e.g. 54xx for prod, 55xx for dev)
and put the environment name in your shell prompt or `application_name` so you
always know where you are connected. If the tunnel drops (`connection refused`),
restart it — do not loop reconnects from the script.

## 5. Deleting data — two steps, always

1. **Inventory (read-only)**: per-table counts of exactly what would be deleted,
   with the scope stated explicitly. Delete nothing yet.
2. **Explicit OK** from the data owner. If the scope is ambiguous (test vs real
   users, include ingestion history or not), ask before writing SQL.
3. **Execute** in one FK-safe transaction (children → parents), with before/after
   counts, rollback on any error, and a final verification that the scope is empty.

A request phrased as "delete X" still goes through step 1 and 2. Full SQL in
`docs/deletion-protocol.md`.

## 6. Invoking deployed jobs instead of writing SQL

Prefer re-running the system's own code path (invoke the job, re-drive the
queue) over hand-written UPDATEs to derived tables. Hand edits bypass business
rules and audit trails and are the hardest changes to explain later.

## Checklist

- [ ] Correct environment confirmed; prod treated as read-only unless approved now
- [ ] Credentials from the secret store; none written anywhere
- [ ] `connect_timeout`, `statement_timeout`, `lock_timeout`, idle-in-txn timeout set
- [ ] `try/finally close`; writes commit or roll back before close; reads autocommit
- [ ] No retry loops; command wrapped in `timeout`; unbuffered output
- [ ] Deletes: inventory shown → approval → single FK-safe transaction → verified zero
- [ ] Hung statement: diagnosed with `pg_stat_activity` before cancelling anything
