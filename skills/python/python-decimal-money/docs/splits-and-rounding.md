# Splits and Rounding

## The problem

Split 100.00 three ways: `100 / 3 = 33.333…` → each rounds to 33.33 → total
99.99. One cent vanishes. Over thousands of payouts the ledger no longer
reconciles with the source amount.

Rule: **after rounding, the parts must sum exactly to the rounded total.**

## Largest-remainder allocation

Allocate the floor of each share in minor units, then hand the leftover cents
to the parts with the largest fractional remainders (ties broken
deterministically).

```python
from decimal import Decimal, ROUND_FLOOR

CENT = Decimal("0.01")


def allocate(total: Decimal, weights: list[Decimal], unit: Decimal = CENT) -> list[Decimal]:
    """Split `total` proportionally to `weights`; parts sum exactly to `total`.

    Works for equal splits (weights all 1) and percentage splits
    (weights 0.5, 0.3, 0.2). Deterministic: ties go to the earliest index.
    """
    if not weights:
        raise ValueError("weights must not be empty")
    if any(w < 0 for w in weights):
        raise ValueError("weights must be non-negative")
    weight_sum = sum(weights)
    if weight_sum == 0:
        raise ValueError("weights must not all be zero")

    total = total.quantize(unit)
    units_total = int(total / unit)                       # e.g. 10000 cents
    exact = [Decimal(units_total) * w / weight_sum for w in weights]
    floors = [int(e.to_integral_value(rounding=ROUND_FLOOR)) for e in exact]
    leftover = units_total - sum(floors)

    order = sorted(range(len(weights)), key=lambda i: (-(exact[i] - floors[i]), i))
    for i in order[:leftover]:
        floors[i] += 1
    return [Decimal(n) * unit for n in floors]
```

```python
allocate(Decimal("100.00"), [Decimal(1)] * 3)
# [Decimal('33.34'), Decimal('33.33'), Decimal('33.33')]

allocate(Decimal("10.00"), [Decimal("0.5"), Decimal("0.3"), Decimal("0.2")])
# [Decimal('5.00'), Decimal('3.00'), Decimal('2.00')]
```

For negative totals (refunds, clawbacks) allocate the absolute value and negate
each part, so the leftover cents go to the same parties as in the original split.

## Alternative: residual to a designated party

Some business rules say "round each share, the remainder goes to X" (the
platform, the first party, the house account):

```python
shares = [round_money(total * w) for w in weights[1:]]
shares.insert(0, round_money(total) - sum(shares))   # party 0 absorbs the cents
```

Simpler and auditable, but biased toward one party. Use it only when the rule
says so — and write the rule in the spec.

## Multi-level / cascading calculations

When an amount flows through several layers (gross → fee → tax → each
participant's share), decide per layer:

1. Which values are **persisted** (ledger rows) — those are rounded.
2. Which are **intermediate** — kept at full precision.
3. Which layer **absorbs** rounding differences.

Persist enough to recompute: the base amount, the rate used, and the rounded
result. Store the **rate in effect at the time** (snapshot) rather than joining to
a rate table that may change later — recalculations of past periods must
reproduce the same numbers.

## Sums across many rows

- Sum the **stored** (already rounded) values; never re-derive a total from rates
  and compare — that reintroduces the cents you allocated away.
- In SQL, `SUM(numeric)` is exact. Avoid `SUM(amount::float)` in reports.
- For tax or fees computed on an aggregate (weekly total), compute on the sum of
  rounded line amounts and round once.

## Testing

### Property: parts always sum to the total

```python
import random
from decimal import Decimal

import pytest

from helpers.money import allocate


@pytest.mark.parametrize("seed", range(200))
def test_allocate_sums_to_total(seed):
    rnd = random.Random(seed)
    total = Decimal(rnd.randint(0, 10_000_000)) / 100
    weights = [Decimal(rnd.randint(0, 100)) for _ in range(rnd.randint(1, 12))]
    if sum(weights) == 0:
        weights[0] = Decimal(1)

    parts = allocate(total, weights)

    assert sum(parts) == total.quantize(Decimal("0.01"))
    assert all(p >= 0 for p in parts)
    assert all(p == p.quantize(Decimal("0.01")) for p in parts)
```

With Hypothesis available, replace the seeded loop with
`@given(st.decimals(min_value=0, max_value=10**7, places=2), st.lists(...))`.

### Golden cases

```python
@pytest.mark.parametrize("total, weights, expected", [
    ("100.00", [1, 1, 1], ["33.34", "33.33", "33.33"]),
    ("0.01",   [1, 1],    ["0.01", "0.00"]),
    ("0.00",   [1, 2],    ["0.00", "0.00"]),
    ("10.00",  [0, 1],    ["0.00", "10.00"]),
])
def test_allocate_golden(total, weights, expected):
    parts = allocate(Decimal(total), [Decimal(w) for w in weights])
    assert parts == [Decimal(e) for e in expected]
```

### Rounding-mode tests

Pin the half cases so a refactor cannot silently switch modes:

```python
def test_round_money_half_up():
    assert round_money("2.345") == Decimal("2.35")
    assert round_money("2.344999") == Decimal("2.34")
    assert round_money("-2.345") == Decimal("-2.35")
```

### Regression baseline

Before refactoring a calculation engine, snapshot the outputs (ledger rows and
totals) for a known period. After the change, recompute and assert they are
**identical**. Any difference must be explained by an intended rule change.
