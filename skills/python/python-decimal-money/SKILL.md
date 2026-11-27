---
name: python-decimal-money
description: >
  Correct money and rate arithmetic in Python: Decimal construction from str,
  quantize with explicit rounding (HALF_UP vs HALF_EVEN), rounding only at
  boundaries, percentages, precision for rates vs money, splitting an amount
  across N parties so the parts sum exactly (largest remainder), PostgreSQL
  NUMERIC + SQLAlchemy Numeric mapping, JSON serialization, and property-style
  tests. Use when writing any code that computes payouts, prices, fees, taxes,
  splits or percentages, or that stores/serializes monetary values.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Python Decimal for Money

`0.1 + 0.2 != 0.3` in binary floating point. Every currency bug report that
says "off by one cent" traces back to a float or to rounding at the wrong step.

## Reference docs

| Topic | Read |
|---|---|
| Distributing amounts across N parties, multi-step calculations, tests | `docs/splits-and-rounding.md` |

## 1. Construct from `str`, never from `float`

```python
from decimal import Decimal

Decimal(0.1)          # Decimal('0.1000000000000000055511151231257827021181583404541015625')
Decimal("0.1")        # Decimal('0.1')
Decimal(str(0.1))     # Decimal('0.1') — acceptable when a float already exists
```

```python
# helpers/money.py
from decimal import Decimal, ROUND_HALF_UP, InvalidOperation

CENT = Decimal("0.01")


def to_decimal(value, default: Decimal | None = Decimal("0")) -> Decimal:
    """Parse API/DB values safely. Strings and ints are exact; floats go via str()."""
    if value is None or value == "":
        if default is None:
            raise ValueError("amount is required")
        return default
    if isinstance(value, Decimal):
        return value
    if isinstance(value, bool):
        raise TypeError("bool is not an amount")
    try:
        return Decimal(str(value).strip().replace(",", ""))  # "1,234.50" -> 1234.50
    except InvalidOperation as exc:
        raise ValueError(f"invalid amount: {value!r}") from exc


def round_money(value) -> Decimal:
    return to_decimal(value).quantize(CENT, rounding=ROUND_HALF_UP)
```

- Parse JSON with `json.loads(raw, parse_float=Decimal)` so amounts never pass
  through float at all.
- Treat a missing amount explicitly: defaulting to `0` silently pays nothing;
  for required fields pass `default=None` and fail.
- Strip thousands separators only if your inputs use them consistently; locale
  formats (`1.234,50`) need explicit parsing.

## 2. Choose the rounding mode deliberately

| Mode | 2.345 → | 2.355 → | Use for |
|---|---|---|---|
| `ROUND_HALF_UP` | 2.35 | 2.36 | Invoices, payouts, what humans and most contracts expect |
| `ROUND_HALF_EVEN` (banker's) | 2.34 | 2.36 | Aggregating many values: no upward bias over millions of rows |
| `ROUND_DOWN` (truncate) | 2.34 | 2.35 | When a rule says "never pay more than computed" |

Python's default context uses `ROUND_HALF_EVEN`. Always pass `rounding=`
explicitly in `quantize` — implicit context is a hidden global.

Write the rule down (spec, docstring) and match it in SQL: PostgreSQL
`round(numeric, 2)` rounds half **away from zero** (same as HALF_UP for positive
values); `trunc()` truncates. Mismatched rounding between Python and a stored
procedure creates one-cent reconciliation differences.

## 3. Round at boundaries, not in the middle

```python
# Wrong: rounding intermediate values compounds error
fee   = round_money(amount * rate)
tax   = round_money(fee * tax_rate)
net   = round_money(amount - fee - tax)

# Right: compute at full precision, round each value that is *stored or paid*
fee_exact = amount * rate
tax_exact = fee_exact * tax_rate
fee, tax  = round_money(fee_exact), round_money(tax_exact)
net       = round_money(amount) - fee - tax          # derived from rounded parts
```

The last line matters: when components are displayed or stored, derive totals
from the **rounded** components so `fee + tax + net == amount` exactly.

## 4. Precision: rates vs money

| Kind | Example | Scale | Column |
|---|---|---|---|
| Money | payout, price, fee | 2 (or currency minor units) | `NUMERIC(14, 2)` |
| Rate / unit price | price per unit, FX rate | 6–8 | `NUMERIC(18, 8)` |
| Percentage | 12.5 % | store as fraction `0.125` with 4–6 scale | `NUMERIC(9, 6)` |

- Quantize rates to their own scale (`Decimal("0.00000001")`) — truncating a
  rate to 2 decimals before multiplying by a large quantity loses real money.
- Store percentages as fractions (`0.125`) **or** as percents (`12.5`) — pick one
  per codebase and name columns accordingly (`fee_rate` vs `fee_pct`).

## 5. Database mapping

```python
from sqlalchemy import Numeric
from sqlalchemy.orm import Mapped, mapped_column

class Payout(Base):
    __tablename__ = "payouts"
    amount: Mapped[Decimal] = mapped_column(Numeric(14, 2), nullable=False)
    unit_rate: Mapped[Decimal] = mapped_column(Numeric(18, 8))
```

- `Numeric` returns `Decimal` by default (`asdecimal=True`). Never map money to
  `Float`/`REAL`/`DOUBLE PRECISION`, and avoid Postgres `money` (locale-bound).
- Postgres rounds on insert to the column scale — quantize in Python first so the
  rule is yours, not an implicit cast.
- Changing a column's scale is a migration that rewrites data: decide precision
  up front.

## 6. JSON serialization

`json.dumps(Decimal("1.10"))` raises `TypeError`. Serialize as **string** to keep
precision and trailing zeros:

```python
def json_default(obj):
    if isinstance(obj, Decimal):
        return format(obj, "f")      # "1.10", never "1.1" or "1.1E+1"
    raise TypeError(f"not serializable: {type(obj)}")

json.dumps(payload, default=json_default)
```

API consumers in JavaScript must not `parseFloat` amounts for arithmetic either;
document the string format in the contract.

## Checklist

- [ ] No `float` anywhere in money paths; JSON parsed with `parse_float=Decimal`
- [ ] `quantize(..., rounding=...)` always explicit; mode documented and matched in SQL
- [ ] Rounding only for stored/paid values; totals derived from rounded parts
- [ ] Rates keep their own higher scale
- [ ] `NUMERIC(p, s)` columns, SQLAlchemy `Numeric`
- [ ] Decimals serialized as strings
- [ ] Splits use largest remainder; tests assert parts sum to the total
