# Inbox — Schema, Indexes and SQL

## Table

```sql
CREATE TABLE IF NOT EXISTS order_events_inbox (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  dedup_key     TEXT        NOT NULL,
  source        TEXT        NOT NULL,              -- producer system
  event_type    TEXT        NOT NULL,              -- e.g. 'order.created'
  payload       JSONB       NOT NULL,
  status        TEXT        NOT NULL DEFAULT 'received',
  retry_count   INTEGER     NOT NULL DEFAULT 0,
  last_error    TEXT,
  claimed_at    TIMESTAMPTZ,
  claimed_by    TEXT,
  received_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  processed_at  TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_order_events_inbox_dedup UNIQUE (dedup_key),
  CONSTRAINT ck_order_events_inbox_status
    CHECK (status IN ('received','processing','processed','failed','dead'))
);
```

Notes:

- `TEXT + CHECK` instead of a Postgres `ENUM`: adding a value to a CHECK is a
  plain `ALTER TABLE … DROP/ADD CONSTRAINT`; enum changes are clumsier and
  cannot be removed.
- Keep `payload` raw and complete. Mapping happens in the processor so a mapping
  bug is fixed by re-driving, not by asking the producer to resend.
- If one inbox serves several event families, add a `scope` column and filter by
  it in the claim so each sweeper only drains what it owns.

## Indexes

```sql
-- Claim path: only non-terminal rows, in arrival order.
CREATE INDEX IF NOT EXISTS ix_order_events_inbox_pending
  ON order_events_inbox (received_at, id)
  WHERE status IN ('received','failed','processing');

-- Ops lookups by business reference inside the payload (optional).
CREATE INDEX IF NOT EXISTS ix_order_events_inbox_order_ref
  ON order_events_inbox ((payload->>'orderRef'));
```

The partial index stays small no matter how many processed rows accumulate.
Archive or partition `processed` rows older than the retention window.

## Insert (receiver)

```sql
INSERT INTO order_events_inbox (dedup_key, source, event_type, payload)
VALUES ($1, $2, $3, $4::jsonb)
ON CONFLICT (dedup_key) DO NOTHING
RETURNING id;
```

Dedup key choices, best first:

1. Producer's immutable event ID.
2. Hash of the semantic identity: `sha256(source || event_type || entity_id || occurred_at)`.
3. Never: gateway request ID, Lambda request ID, `now()`.

## Claim

```sql
UPDATE order_events_inbox
SET status = 'processing', claimed_at = now(), claimed_by = :run_id, updated_at = now()
WHERE id IN (
  SELECT id FROM order_events_inbox
  WHERE status = 'received'
     OR (status = 'failed'     AND retry_count < :max_retries)
     OR (status = 'processing' AND claimed_at < now() - make_interval(mins => :stale_minutes))
  ORDER BY received_at, id
  LIMIT :batch
  FOR UPDATE SKIP LOCKED)
RETURNING id;
-- COMMIT right after.
```

Ordering per entity: if events for the same `orderRef` must apply in order,
claim only the **oldest pending row per entity** (`DISTINCT ON (payload->>'orderRef')`)
or make the handler tolerate out-of-order events (compare a version/timestamp
and ignore older ones). The second option is usually simpler and more robust.

## Complete / fail

```sql
-- success (inside the row's savepoint)
UPDATE order_events_inbox
SET status = 'processed', processed_at = now(), last_error = NULL, updated_at = now()
WHERE id = :id AND claimed_by = :run_id;

-- infra failure (after rolling back the savepoint)
UPDATE order_events_inbox
SET retry_count = retry_count + 1,
    status      = CASE WHEN retry_count + 1 >= :max_retries THEN 'dead' ELSE 'failed' END,
    last_error  = left(:error, 2000),
    updated_at  = now()
WHERE id = :id AND claimed_by = :run_id;
```

`AND claimed_by = :run_id` protects against a slow run overwriting a row that a
newer run already reclaimed as stale.

## Sweeper skeleton (Python, SQLAlchemy)

```python
def lambda_handler(event, context):
    run_id = context.aws_request_id
    totals = Counter()
    with SessionLocal() as session:
        totals["review_retried"] = retry_resolved_reviews(session, run_id)
        while context.get_remaining_time_in_millis() > SAFETY_MARGIN_MS:
            ids = claim_batch(session, run_id, BATCH_SIZE)   # commits
            if not ids:
                break
            for k, v in process_batch(session, ids, run_id).items():
                totals[k] += v
            session.commit()
    logger.info("inbox sweep done", extra={"correlation_id": run_id, "details": dict(totals)})
    return dict(totals)
```

- Raise on unexpected top-level errors so the scheduler/Lambda records a failure;
  returning a "500" dict from a scheduled Lambda is reported as success.
- Reserved concurrency of 1 is optional: `SKIP LOCKED` already makes parallel
  runs safe, but a single runner keeps DB connections predictable.

## Re-drive

```sql
-- Re-drive dead rows after a fix is deployed
UPDATE order_events_inbox
SET status = 'failed', retry_count = 0, last_error = NULL, updated_at = now()
WHERE status = 'dead' AND event_type = 'order.created';
```

Re-driving is safe only because domain writes are idempotent. Verify that
before running it.
