# Database Sessions in Lambda (SQLAlchemy 2.x)

## Engine tuned for one request per container

A Lambda container handles **one event at a time**. A default pool (5 + 10
overflow) per container multiplies into hundreds of idle connections at scale
and exhausts `max_connections` on a small RDS instance.

```python
# models.py
from sqlalchemy import create_engine
from sqlalchemy.engine import URL
from sqlalchemy.orm import DeclarativeBase, sessionmaker

from util import get_config

class Base(DeclarativeBase):
    pass

def build_engine():
    url = URL.create(
        "postgresql+psycopg2",
        username=get_config("DB_USER_SSM"),
        password=get_config("DB_PASSWORD_SSM"),   # URL.create escapes special chars
        host=get_config("DB_HOST_SSM"),
        port=int(get_config("DB_PORT_SSM", default="5432")),
        database=get_config("DB_NAME_SSM"),
    )
    return create_engine(
        url,
        pool_size=1,
        max_overflow=0,
        pool_pre_ping=True,      # frozen containers wake up with dead sockets
        pool_recycle=300,        # below any proxy/NAT idle timeout
        connect_args={"connect_timeout": 5, "application_name": "orders-ingest"},
    )

engine = build_engine()
SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)
```

- Build the URL with `URL.create`, never an f-string: a password containing `@`
  or `/` silently breaks the f-string version.
- Behind **RDS Proxy**, use `poolclass=NullPool`: the proxy pools, the Lambda
  should not hold connections between invocations.
- Reserved concurrency on the function is your real connection cap:
  `max_db_connections ≥ reserved_concurrency × pool_size + headroom`.

## Session per invocation

```python
from contextlib import contextmanager

@contextmanager
def session_scope():
    session = SessionLocal()
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

Do not keep a module-level session: a failed transaction left in a warm
container poisons the next invocation with `PendingRollbackError`.

## Savepoint per item

```python
def process_items(session, items, correlation_id):
    results = {"ok": 0, "failed": []}
    for item in items:
        item_id = item.get("id", "unknown")
        try:
            with session.begin_nested():            # SAVEPOINT
                orders_service.upsert(session, item)
            results["ok"] += 1
        except Exception as exc:                     # savepoint already rolled back
            logger.exception("item failed", extra={"correlation_id": correlation_id,
                                                    "details": {"item_id": item_id}})
            results["failed"].append(item_id)
    return results
```

The outer transaction commits the successful items; failures are reported.
Decide explicitly what happens to failures: retry (SQS partial failure), park in
an exceptions table for manual review, or drop with an error log — never silently.

## SQS partial batch response

Enable `FunctionResponseTypes: [ReportBatchItemFailures]` on the event source
mapping, then:

```python
def handle_sqs(event, context):
    failures = []
    with session_scope() as session:
        for record in event["Records"]:
            try:
                with session.begin_nested():
                    handle_message(session, json.loads(record["body"]))
            except Exception:
                logger.exception("message failed",
                                 extra={"details": {"message_id": record["messageId"]}})
                failures.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failures}
```

If the **commit** itself fails, `session_scope` raises → the whole batch is
retried, which is correct because nothing was persisted.

FIFO queues: once a message fails, report it **and every later message of the
same group** as failed, or ordering breaks.

## Idempotency

At-least-once delivery means every handler sees duplicates. Make writes
idempotent at the database:

```python
from sqlalchemy.dialects.postgresql import insert

stmt = insert(Order).values(**row).on_conflict_do_update(
    index_elements=[Order.external_ref],
    set_={"status": row["status"], "updated_at": func.now()},
)
session.execute(stmt)
```

A unique constraint on the natural key (`external_ref`, `dedup_key`) is the
only dedup that survives concurrency; "check then insert" in Python does not.

## Work queues in Postgres (inbox pattern)

For scheduled sweeps over a table of pending work, claim rows in a **short,
separate transaction** so concurrent runs never take the same row:

```sql
UPDATE inbox SET status = 'processing', claimed_at = now(), claimed_by = :run_id
WHERE id IN (
  SELECT id FROM inbox
  WHERE status = 'received'
     OR (status = 'failed' AND retry_count < :max_retries)
     OR (status = 'processing' AND claimed_at < now() - interval '10 minutes')
  ORDER BY received_at, id
  LIMIT :batch
  FOR UPDATE SKIP LOCKED)
RETURNING id;
```

Commit the claim immediately, then process each claimed row in its own savepoint
and mark it `processed` or `failed` (incrementing `retry_count`). The stale
`processing` clause recovers rows from a run that crashed mid-way. Index
`(status, received_at)`.

## Migrations and seeds

- Alembic (or versioned SQL) applied by the deploy pipeline before the new code
  receives traffic. Expand → migrate → contract for breaking changes.
- Reference data (statuses, types, settings) seeded with idempotent
  `INSERT ... ON CONFLICT DO NOTHING` in a migration or a one-shot deploy task.
- The handler assumes the schema exists. If it does not, fail fast with a clear
  error instead of creating tables at runtime.
