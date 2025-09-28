# Testing for Patterns: Spotting Wickets, Boundaries, Reviews

`str.contains` and `str.match` quickly identify events.


```python
import pandas as pd

commentary = pd.Series([
    "1.1 Starc to Rohit, FOUR through covers",
    "1.2 Starc to Rohit, dot ball",
    "1.3 Starc to Rohit, SIX over square leg",
    "2.1 Hazlewood to Gill, single",
    "2.2 Hazlewood to Gill, OUT! edged to slip",
], name="ball")
```

```python
wickets = commentary.str.contains('OUT', regex=False)
commentary[wickets]
```

Complex example: identify review calls.
```python
drs = commentary.str.contains(r'review', case=False)
```

Combine multiple patterns with regex alternation (`'six|four'`) to flag highlight-worthy deliveries.
