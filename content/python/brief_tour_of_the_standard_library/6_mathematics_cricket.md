# Mathematics: Crunching Strike Rates and Projections

Modules like `math`, `statistics`, and `fractions` power the quantitative side of cricket analysis.

## Core math helpers
```python
import math

angle = math.radians(32)
trajectory = 95 * math.cos(angle)
print(f"Projected distance: {trajectory:.1f} m")
```
`math` handles trigonometry and advanced functions useful for modelling shot arcs.

## Statistics for averages
```python
from statistics import mean, median

scores = [78, 45, 91, 23]
print(mean(scores))
print(median(scores))
```
`statistics` simplifies batting-average and median calculations.

## Ratios with precision
```python
from fractions import Fraction

strike_rate = Fraction(78, 52) * 100
print(float(strike_rate))
```
`Fraction` keeps exact values when precision matters, such as DLS calculations.

Math modules ensure your cricket insights stay numerically sound.
