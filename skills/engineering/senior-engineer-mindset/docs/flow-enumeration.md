# Flow Enumeration — Worked Example

**Task:** "Add an endpoint that receives a partner webhook and creates an order."

A junior reading: parse JSON, insert a row, return 200. Below is the senior reading:
every flow, the decision for it, and the test that pins it.

## 1. Contract first

```
POST /webhooks/partner/orders
Headers: X-Signature: sha256=<hex>, X-Event-Id: <uuid>, X-Timestamp: <unix>
Body:    { "eventId", "type": "order.created", "occurredAt", "data": { "externalId", "customerRef", "lines": [...] } }
```

Decisions made up front:

| Concern | Decision | Why |
|---|---|---|
| Authenticity | HMAC over `timestamp + "." + rawBody`, constant-time compare, reject if `|now - ts| > 5 min` | Blocks forgery and replay |
| Idempotency key | Partner `eventId` (stable across partner retries) | A gateway request ID changes on every retry and would create duplicates |
| Business uniqueness | `UNIQUE (partner_id, external_id)` on `orders` | Two different events may describe the same order |
| Processing mode | Validate + persist to an inbox table, return `202`, process async | Partner timeouts are short; our work may be slow |
| Ordering | Per-order sequencing by `occurredAt`; ignore events older than current state | Partner may deliver out of order |

## 2. Flows and their tests

### Happy path
| # | Flow | Expected | Test |
|---|---|---|---|
| H1 | Valid, new event | `202`, inbox row `received` | `test_valid_event_is_accepted_and_stored` |
| H2 | Worker processes inbox row | Order created, inbox `processed` | `test_worker_creates_order_from_inbox` |

### Edge values
| # | Flow | Expected | Test |
|---|---|---|---|
| E1 | `lines` empty | `422`, nothing stored | `test_empty_lines_rejected` |
| E2 | Quantity 0 or negative | `422` | `test_non_positive_quantity_rejected` |
| E3 | Unknown `type` | `202` + inbox `ignored` (forward compatible) | `test_unknown_type_is_acknowledged_not_processed` |
| E4 | Body over size limit | `413` | `test_oversized_body_rejected` |
| E5 | Money as float string `"10.10"` | Parsed as decimal, not float | `test_amount_parsed_as_decimal` |

### Idempotency
| # | Flow | Expected | Test |
|---|---|---|---|
| I1 | Same `eventId` twice | Second returns `200` (already received), one inbox row | `test_duplicate_event_id_is_idempotent` |
| I2 | Different `eventId`, same `externalId` | Inbox accepts; worker upserts, no second order | `test_same_external_id_does_not_duplicate_order` |
| I3 | Worker crashes after insert, before marking processed | Retry finds the order, marks processed, no duplicate | `test_worker_retry_after_partial_failure` |

### Ordering and state
| # | Flow | Expected | Test |
|---|---|---|---|
| O1 | `order.cancelled` arrives before `order.created` | Stored; worker parks it until the order exists (bounded retries) | `test_cancel_before_create_is_parked` |
| O2 | Older `order.updated` after a newer one | Ignored, logged as stale | `test_stale_update_is_ignored` |
| O3 | Update on a cancelled (terminal) order | Rejected by domain rule, inbox `failed` with reason | `test_update_on_terminal_order_rejected` |

### Referential integrity
| # | Flow | Expected | Test |
|---|---|---|---|
| R1 | `customerRef` unknown | Order not created; routed to a manual-review queue | `test_unknown_customer_goes_to_review` |
| R2 | Product in a line belongs to another tenant | `422` at receipt if resolvable, otherwise review | `test_cross_tenant_product_rejected` |

### Concurrency
| # | Flow | Expected | Test |
|---|---|---|---|
| C1 | Two workers claim the inbox at once | `FOR UPDATE SKIP LOCKED`; each row processed once | `test_concurrent_claim_is_exclusive` |
| C2 | Same `eventId` posted twice in parallel | Unique constraint wins; loser gets `200` | `test_parallel_duplicate_posts` |
| C3 | Worker dies holding a claim | Claim older than N minutes is reclaimable | `test_stale_claim_is_reclaimed` |

### Security
| # | Flow | Expected | Test |
|---|---|---|---|
| S1 | Missing or bad signature | `401`, nothing stored, no body echoed | `test_bad_signature_rejected` |
| S2 | Timestamp outside window | `401` | `test_replayed_request_rejected` |
| S3 | Payload contains PII | Logged only as masked fields | `test_logs_do_not_contain_raw_pii` |

### Failure
| # | Flow | Expected | Test |
|---|---|---|---|
| F1 | DB unavailable at receipt | `503` so the partner retries | `test_db_down_returns_retryable_status` |
| F2 | Poison row keeps failing | After 5 attempts → `failed` permanently + alarm | `test_poison_row_stops_after_max_retries` |
| F3 | One bad row in a batch of 50 | 49 processed; 1 failed in its own savepoint | `test_one_bad_row_does_not_sink_batch` |

## 3. What changed versus the literal ask

| Literal ask | Senior delivery |
|---|---|
| Insert and return 200 | Verify signature, persist to inbox, return 202, process async |
| Dedup by request ID | Dedup by partner event ID + DB unique on business key |
| Trust payload order | Explicit ordering rule and stale-event handling |
| Errors → 500 | Truthful codes: 401 / 413 / 422 / 200-replay / 503 |

## 4. Writing it down

The table above goes into the spec (see `spec-driven-design-docs`) under **Flows and
edge cases**. Test names are the acceptance criteria. A reviewer can check coverage by
matching rows to tests, and any flow without a test is an explicit, documented gap.
