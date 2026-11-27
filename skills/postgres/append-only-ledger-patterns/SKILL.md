---
name: append-only-ledger-patterns
description: >
  Design patterns for money ledgers on PostgreSQL: immutable entries with
  reversing corrections, point-in-time snapshots of rates and hierarchies,
  idempotent period aggregation into payouts, deductions applied through an
  allocation table, explicit status state machines, NUMERIC arithmetic with a
  single rounding policy, audit trails, scoped scheduled runs, and
  reconciliation queries. Use when building payouts, incentives, rewards,
  balances, invoicing or any feature where money totals must be explainable.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Append-Only Ledger Patterns

If someone asks "why is this amount X?", the ledger alone must answer it —
without reading code history or guessing what a rate was three months ago.

## Reference docs

| Topic | Read |
|---|---|
| DDL for snapshots, entries, payouts, deductions, allocations, audit | `docs/schema.md` |

## 1. Entries are immutable

- `ledger_entries` rows are **inserted, never updated in amount or party**.
- A correction is a **reversing entry** (same amount, opposite sign, `reverses_entry_id`
  pointing at the original) plus, if needed, a new correct entry.
- Status columns that move (`pending → approved → paid`) are allowed, but every
  transition is validated (§4) and logged (§7).
- No `DELETE` in application code. Test-data cleanup follows the deletion
  protocol in `postgres-safe-data-operations`.

Why: payouts already sent were computed from the old values. Updating in place
makes historical payouts impossible to reproduce and audit.

## 2. Snapshot the inputs at event time

Anything that can change later and affects the amount is frozen when the
business event happens:

- The rate or percentage (`rate_at_time`), the tier/rank, the plan version.
- The hierarchy (who is upline of whom) — one snapshot row per participant.
- Prices or base amounts received from external systems.

```sql
INSERT INTO order_participant_snapshots (order_id, party_id, role, level, rate_at_time)
SELECT :order_id, p.party_id, p.role, p.level, r.rate
FROM resolve_participants(:order_id) p
JOIN rates r ON r.tier_id = p.tier_id AND r.valid_during @> :event_date::date
ON CONFLICT (order_id, party_id, role) DO NOTHING;   -- first snapshot wins
```

A recalculation reads the snapshot, never the current rate table. Only an
explicit, audited "re-snapshot" operation may change it.

## 3. Money arithmetic

- Columns: `NUMERIC(14,2)` for amounts, `NUMERIC(9,6)`+ for rates. No floats.
- Code: `Decimal` (Python), a decimal library (JS/TS) — never binary floats.
  Convert via `Decimal(str(value))`, never `Decimal(float_value)`.
- One rounding policy, in one helper (`round_money`, `ROUND_HALF_UP` to cents),
  applied at a defined point: **round each entry, then sum entries**. Document it.
- When splitting an amount across N parties, assign the rounding remainder
  deterministically (e.g. to the last or largest share) so the parts sum exactly
  to the whole.

## 4. Explicit state machines

```sql
ALTER TABLE ledger_entries ADD CONSTRAINT ck_ledger_entries_status
  CHECK (status IN ('pending','approved','held','paid','reversed'));
```

Allowed transitions live in code (or a `status_transitions` table) and are
enforced in one function. Illegal transitions raise — never silently skip.
Make terminal states (`paid`, `reversed`) truly terminal.

## 5. Period aggregation (payouts) is idempotent

- One payout row per `(party_id, period_start, scope)` — enforced by `UNIQUE`.
- The run for a period either:
  - **rebuilds** unpaid payouts for the period inside one transaction (delete
    unpaid payout rows and their allocations, re-aggregate from entries), or
  - **upserts** with `ON CONFLICT (party_id, period_start, scope) DO UPDATE`
    only while `status = 'draft'`.
- Entries are linked to the payout that consumed them (`payout_id`), so an entry
  is never counted in two payouts.
- Paid payouts are frozen; late entries roll into the next period.

## 6. Deductions through allocations

Debts, advances and fees are separate records with their own balance. Applying
them to a payout writes **allocation rows** (`deduction_id`, `payout_id`,
`amount`) instead of mutating the deduction amount:

- Outstanding balance = original amount − sum(allocations).
- Partial application across several periods is natural.
- Reversing a payout reverses its allocations; the debt reappears automatically.
- Apply in a deterministic order (oldest first, or by priority) and never allocate
  more than the payout's available net.

## 7. Audit trail

Every state change, recalculation and manual adjustment writes an audit row:
entity, entity id, action, old/new values (JSONB), actor (user or run id),
reason, timestamp. Manual adjustments require a reason.

## 8. Scheduled runs per scope

- If different product lines or tenants have different cut-offs, run one job per
  scope with its own window (`{"scope": "standard"}`), staggered in time. A
  missing scope parameter is an error, not "run everything".
- Compute the window in a single helper in an explicit timezone, store
  `period_start`/`period_end` on the payout, and log them.
- Runs are re-runnable for the same window with the same result (§5).

## 9. Reconciliation

Run after every period close and alarm on any non-empty result:

```sql
-- Every approved entry of the period belongs to exactly one payout
SELECT e.id FROM ledger_entries e
WHERE e.status IN ('approved','paid') AND e.payout_id IS NULL
  AND e.effective_date < :period_end;

-- Payout gross equals the sum of its entries
SELECT p.id, p.gross_amount, sum(e.amount) AS entries_total
FROM payouts p JOIN ledger_entries e ON e.payout_id = p.id
GROUP BY p.id, p.gross_amount
HAVING p.gross_amount <> sum(e.amount);
```

## Checklist

- [ ] Entries never updated in amount/party; corrections are reversing entries
- [ ] Rates, tiers and hierarchy snapshotted at event time; recalcs read snapshots
- [ ] `NUMERIC` in DB, decimal in code, one documented rounding helper
- [ ] Status transitions validated in one place; terminal states final
- [ ] Payouts unique per party/period/scope; runs idempotent; paid payouts frozen
- [ ] Deductions applied via allocation rows, deterministic order
- [ ] Audit row for every change and manual adjustment
- [ ] Reconciliation queries run and alarm after each period
