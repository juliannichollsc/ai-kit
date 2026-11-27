# Ledger Schema (PostgreSQL 15+)

A minimal, generic schema. Rename to your domain; keep the shape.

## Parties, orders, snapshots

```sql
CREATE TABLE parties (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  external_ref TEXT NOT NULL UNIQUE,
  display_name TEXT NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE orders (
  id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  external_ref TEXT NOT NULL,
  scope        TEXT NOT NULL,                       -- product line / tenant
  base_amount  NUMERIC(14,2) NOT NULL,
  event_date   DATE NOT NULL,
  status       TEXT NOT NULL DEFAULT 'pending_data',
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_orders_scope_ref UNIQUE (scope, external_ref)
);

-- Who participates in an order and at what rate — frozen at event time.
CREATE TABLE order_participant_snapshots (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id      BIGINT NOT NULL REFERENCES orders(id),
  party_id      BIGINT NOT NULL REFERENCES parties(id),
  role          TEXT NOT NULL,                      -- 'owner', 'upline'
  level         INTEGER NOT NULL DEFAULT 0,
  rate_at_time  NUMERIC(9,6) NOT NULL,
  snapshot_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_ops_order_party_role UNIQUE (order_id, party_id, role)
);
```

## Payouts

```sql
CREATE TABLE payouts (
  id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  party_id       BIGINT NOT NULL REFERENCES parties(id),
  scope          TEXT NOT NULL,
  period_start   DATE NOT NULL,
  period_end     DATE NOT NULL,
  gross_amount   NUMERIC(14,2) NOT NULL DEFAULT 0,
  deductions     NUMERIC(14,2) NOT NULL DEFAULT 0,
  tax_amount     NUMERIC(14,2) NOT NULL DEFAULT 0,
  net_amount     NUMERIC(14,2) GENERATED ALWAYS AS (gross_amount - deductions - tax_amount) STORED,
  status         TEXT NOT NULL DEFAULT 'draft',
  run_id         TEXT NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_payouts_party_period UNIQUE (party_id, scope, period_start),
  CONSTRAINT ck_payouts_status CHECK (status IN ('draft','approved','paid','void')),
  CONSTRAINT ck_payouts_period CHECK (period_end >= period_start)
);
```

## Ledger entries

```sql
CREATE TABLE ledger_entries (
  id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  order_id           BIGINT NOT NULL REFERENCES orders(id),
  party_id           BIGINT NOT NULL REFERENCES parties(id),
  snapshot_id        BIGINT REFERENCES order_participant_snapshots(id),
  entry_type         TEXT NOT NULL,                 -- 'base', 'override', 'bonus', 'reversal'
  amount             NUMERIC(14,2) NOT NULL,        -- signed
  effective_date     DATE NOT NULL,
  status             TEXT NOT NULL DEFAULT 'pending',
  reverses_entry_id  BIGINT REFERENCES ledger_entries(id),
  payout_id          BIGINT REFERENCES payouts(id),
  idempotency_key    TEXT NOT NULL,
  created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_ledger_entries_idem UNIQUE (idempotency_key),
  CONSTRAINT ck_ledger_entries_status
    CHECK (status IN ('pending','approved','held','paid','reversed')),
  CONSTRAINT ck_ledger_entries_reversal
    CHECK ((entry_type = 'reversal') = (reverses_entry_id IS NOT NULL))
);

CREATE INDEX ix_ledger_entries_party_status ON ledger_entries (party_id, status);
CREATE INDEX ix_ledger_entries_payout      ON ledger_entries (payout_id);
CREATE UNIQUE INDEX uq_ledger_entries_single_reversal
  ON ledger_entries (reverses_entry_id) WHERE reverses_entry_id IS NOT NULL;
```

`idempotency_key` = deterministic from the business identity, e.g.
`order:<id>:party:<id>:type:base`. Re-running the generator inserts nothing new.

Guard immutability in the database, not only in code:

```sql
CREATE OR REPLACE FUNCTION fn_ledger_entries_immutable() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF NEW.amount IS DISTINCT FROM OLD.amount
     OR NEW.party_id IS DISTINCT FROM OLD.party_id
     OR NEW.order_id IS DISTINCT FROM OLD.order_id THEN
    RAISE EXCEPTION 'ledger entry % is immutable; post a reversal instead', OLD.id;
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER trg_ledger_entries_immutable
BEFORE UPDATE ON ledger_entries
FOR EACH ROW EXECUTE FUNCTION fn_ledger_entries_immutable();
```

## Deductions and allocations

```sql
CREATE TABLE deductions (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  party_id      BIGINT NOT NULL REFERENCES parties(id),
  deduction_type TEXT NOT NULL,                     -- 'advance', 'fee', 'chargeback'
  original_amount NUMERIC(14,2) NOT NULL CHECK (original_amount > 0),
  priority      INTEGER NOT NULL DEFAULT 100,
  status        TEXT NOT NULL DEFAULT 'open',       -- 'open', 'settled', 'cancelled'
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payout_allocations (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  payout_id     BIGINT NOT NULL REFERENCES payouts(id),
  deduction_id  BIGINT NOT NULL REFERENCES deductions(id),
  amount        NUMERIC(14,2) NOT NULL CHECK (amount > 0),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT uq_payout_allocations UNIQUE (payout_id, deduction_id)
);

CREATE VIEW deduction_balances AS
SELECT d.id, d.party_id, d.original_amount,
       d.original_amount - coalesce(sum(a.amount), 0) AS outstanding
FROM deductions d
LEFT JOIN payout_allocations a ON a.deduction_id = d.id
GROUP BY d.id;
```

## Audit trail

```sql
CREATE TABLE ledger_audit (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  entity      TEXT NOT NULL,                        -- 'ledger_entries', 'payouts'
  entity_id   BIGINT NOT NULL,
  action      TEXT NOT NULL,                        -- 'status_change', 'recalc', 'manual_adjustment'
  old_values  JSONB,
  new_values  JSONB,
  actor       TEXT NOT NULL,                        -- user id or run id
  reason      TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_ledger_audit_entity ON ledger_audit (entity, entity_id);
```

## Period rebuild (draft payouts only)

```sql
BEGIN;
DELETE FROM payout_allocations a USING payouts p
 WHERE a.payout_id = p.id AND p.scope = :scope AND p.period_start = :start AND p.status = 'draft';
UPDATE ledger_entries e SET payout_id = NULL
  FROM payouts p WHERE e.payout_id = p.id AND p.scope = :scope
   AND p.period_start = :start AND p.status = 'draft';
DELETE FROM payouts WHERE scope = :scope AND period_start = :start AND status = 'draft';
-- re-aggregate approved entries, insert payouts, link entries, allocate deductions
COMMIT;
```
