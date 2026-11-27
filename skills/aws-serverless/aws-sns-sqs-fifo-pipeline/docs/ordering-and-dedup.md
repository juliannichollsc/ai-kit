# Ordering and Deduplication

## What FIFO actually guarantees

- **Ordering** is per `MessageGroupId`, not per queue. Messages in different groups
  are delivered in parallel; messages in the same group strictly in order, one
  in-flight batch at a time.
- **Deduplication** drops a message whose `MessageDeduplicationId` was seen in the
  last **5 minutes**. After that window, the same id is accepted again.
- SNS FIFO → SQS FIFO preserves group and dedup ids end to end.

So FIFO gives you *per-entity serialization* and *short-window dedup*. It does not
give you exactly-once processing. Consumers must still be idempotent.

## Choosing `MessageGroupId`

| Choice | Effect |
|---|---|
| Business entity id (`orderId`, `customerId`) | Events for one entity in order; many entities in parallel. **Default.** |
| Constant (`"all"`) | Global order, throughput of a single consumer. Rarely justified. |
| Random / request id | No ordering at all — use a standard queue instead. |

Pick the entity whose state transitions must not interleave. If events for an
order can also affect its customer, decide which aggregate owns consistency and
group by that. A hot entity (thousands of events) blocks only its own group.

Head-of-line blocking: while a message in a group is failing and retrying, the
rest of that group waits. A low `maxReceiveCount` moves the poison message to the
DLQ so the group can continue — but later messages may then apply out of order
relative to the one that failed. Consumers should tolerate that (see below).

## Choosing `MessageDeduplicationId`

| Source | Verdict |
|---|---|
| Provider's event id (`body.id`, `X-Event-Id` header) | Best. Stable across partner retries |
| SHA-256 of canonicalized payload | Good when no event id exists. Canonicalize key order first |
| `ContentBasedDeduplication: true` | Same as hash of raw body; breaks if partners add a timestamp field per retry |
| API Gateway `requestId` / random UUID | Wrong. Every retry is "new"; dedup never fires |

```python
import hashlib, json

def dedup_id(payload: dict) -> str:
    canonical = json.dumps(payload, sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(canonical.encode()).hexdigest()   # 64 chars, within the 128 limit
```

## Idempotent consumers (beyond five minutes)

Partners retry for hours; operators redrive DLQs days later. Make the *effect*
idempotent at the source of truth.

### Database unique key

```sql
CREATE TABLE processed_events (
  pev_id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  pev_event_id    TEXT NOT NULL,
  pev_consumer    TEXT NOT NULL,
  pev_created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_processed_events UNIQUE (pev_event_id, pev_consumer)
);
```

```python
from sqlalchemy import text

def already_processed(session, event_id: str, consumer: str) -> bool:
    row = session.execute(text("""
        INSERT INTO processed_events (pev_event_id, pev_consumer)
        VALUES (:e, :c)
        ON CONFLICT (pev_event_id, pev_consumer) DO NOTHING
        RETURNING pev_id
    """), {"e": event_id, "c": consumer}).first()
    return row is None
```

Run this insert **in the same transaction** as the business write. If the write
rolls back, the marker rolls back too, and a retry processes the event again.

### Natural upserts

Often better than a marker table: write with `INSERT … ON CONFLICT (external_ref)
DO UPDATE` keyed by the partner's reference, so applying the same event twice
produces the same row.

### DynamoDB conditional put

For non-relational consumers: `PutItem` with `ConditionExpression:
attribute_not_exists(pk)` and a TTL longer than the partner's retry horizon.
Powertools for AWS Lambda (`idempotency` utility) implements this pattern.

## Out-of-order tolerance

Even with FIFO, order breaks when a message is dead-lettered and redriven later,
or when two producers emit for the same entity. Defend with:

- **Version or timestamp checks**: apply an update only if
  `incoming.version > stored.version` (`UPDATE … WHERE version < :v`).
- **State machines**: reject illegal transitions (e.g. `cancelled → approved`) and
  route them to a manual-review table instead of failing the message forever.
- **Re-fetch on notification**: treat the event as "entity X changed" and read the
  current state from the partner API, making order irrelevant.

## Batch size and ordering

With FIFO and `BatchSize > 1`, a batch can contain several messages of the same
group in order. Process them sequentially; never `Promise.all` / thread-pool a FIFO
batch, or you reintroduce the races FIFO was chosen to prevent.
