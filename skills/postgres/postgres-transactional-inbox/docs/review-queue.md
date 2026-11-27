# Review Queue — Business Failures That Need a Human

## Infra failure vs business failure

| | Infra failure | Business failure |
|---|---|---|
| Examples | DB timeout, partner API 5xx, network | Referenced customer not found, missing email, incomplete hierarchy, unknown product code |
| Retrying helps? | Yes, automatically | No — same input, same result, until someone fixes data |
| Where it goes | Inbox `failed` → retries → `dead` | Inbox `processed` + one `review_queue` row |
| Who acts | On-call engineer if it reaches `dead` | Operations / data owner |

Mixing them is the classic mistake: business errors burn the retry budget, end
up `dead`, page engineers at night, and the real infra failures drown in noise.

## Schema

```sql
CREATE TABLE IF NOT EXISTS review_reasons (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code        TEXT NOT NULL UNIQUE,            -- 'MISSING_CUSTOMER', 'MISSING_EMAIL'
  description TEXT NOT NULL,
  auto_retry  BOOLEAN NOT NULL DEFAULT true,   -- retry automatically once resolved
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS review_queue (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  reason_id     BIGINT NOT NULL REFERENCES review_reasons(id),
  inbox_id      BIGINT REFERENCES order_events_inbox(id),
  order_id      BIGINT,                         -- domain entity, if it was created
  status        TEXT NOT NULL DEFAULT 'open',
  details       JSONB NOT NULL DEFAULT '{}',    -- what is missing, for the operator
  note          TEXT,                           -- operator's resolution note
  attempts      INTEGER NOT NULL DEFAULT 0,
  resolved_by   TEXT,
  resolved_at   TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT ck_review_queue_status
    CHECK (status IN ('open','resolved','retrying','closed','discarded'))
);

-- At most one open item per (entity, reason): repeated events update it, not duplicate it.
CREATE UNIQUE INDEX IF NOT EXISTS uq_review_queue_open
  ON review_queue (order_id, reason_id)
  WHERE status IN ('open','resolved','retrying');
```

Reasons are **seeded rows**, not string literals sprinkled in code. A code-side
enum mirrors the `code` values; a seed script inserts them with
`ON CONFLICT (code) DO NOTHING`. Adding a reason = enum value + seed row + docs.

## Typed errors in code

```python
class BusinessRuleError(Exception):
    def __init__(self, reason: ReviewReason, details: dict):
        super().__init__(reason.value)
        self.reason, self.details = reason, details

# in the handler
if customer is None:
    raise BusinessRuleError(ReviewReason.MISSING_CUSTOMER,
                            {"customer_ref": payload["customerRef"]})
```

The handler decides; the sweeper only routes by exception type.

## Partial progress: embryonic entities

When the event is valid but enrichment fails (e.g. the owner of the order cannot
be resolved), it is often better to **create the domain row in an incomplete
state** (`status = 'pending_data'`) and link the review item to it, rather than
creating nothing. Benefits: the operator sees the real entity, later events for
the same entity attach to it, and reports show the backlog.

Guard downstream processes so they skip entities in `pending_data`.

## Resolve-and-retry flow

1. Operator fixes the data (adds the customer, corrects the email) through an
   admin UI or API, then marks the item `resolved` with a note.
2. The next sweeper run, **before** draining new inbox rows, picks resolved items:

   ```sql
   UPDATE review_queue
   SET status = 'retrying', attempts = attempts + 1, updated_at = now()
   WHERE id IN (
     SELECT id FROM review_queue
     WHERE status = 'resolved'
     ORDER BY resolved_at
     LIMIT 50
     FOR UPDATE SKIP LOCKED)
   RETURNING id, inbox_id, order_id, reason_id;
   ```

3. For each, re-run the same handler logic on the original inbox payload, in its
   own savepoint.
   - Success → `closed`.
   - Same business error → back to `open` with refreshed `details` (the fix was incomplete).
   - Infra error → back to `resolved` so the next run retries it.
4. `discarded` is a deliberate operator decision (test data, cancelled upstream)
   and must carry a note.

Do not let the operator "resolve" by editing derived tables directly — always
go through the retry so the same code path produces the result.

## Workflow rules (optional)

If some reasons require a sequence (e.g. "fix email" must precede "assign
owner"), store allowed transitions in a `review_workflow (from_reason, to_reason)`
table instead of hard-coding them. Seed it after `review_reasons`, since it
references them.

## Operator-facing queries

```sql
-- Backlog by reason and age
SELECT r.code, q.status, count(*), max(now() - q.created_at) AS oldest
FROM review_queue q JOIN review_reasons r ON r.id = q.reason_id
WHERE q.status IN ('open','resolved','retrying')
GROUP BY r.code, q.status
ORDER BY oldest DESC;
```

Alert when the oldest open item exceeds the business SLA, not on every new item.
