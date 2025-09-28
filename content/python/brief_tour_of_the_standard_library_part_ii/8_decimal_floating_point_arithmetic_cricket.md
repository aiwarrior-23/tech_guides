# Decimal Floating-Point Arithmetic: Precise Scorecard Balancing

The `decimal` module delivers exact decimal arithmetic, crucial when reconciling ticket sales, sponsorship shares, or DLS calculations where rounding errors cause headaches.

## Setting decimal context
```python
from decimal import Decimal, getcontext

getcontext().prec = 6
rate = Decimal("182") / Decimal("30")
print(rate)
```
Decimals store numbers exactly as written, avoiding floating-point surprises.

## Summing financials
```python
fees = [Decimal("125000.50"), Decimal("93450.75"), Decimal("18000.00")]
print(sum(fees))
```
Accurate totals keep financial reports trustworthy.

Decimals keep administrators and accountants confident in every digit.
