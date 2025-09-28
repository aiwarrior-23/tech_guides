# Indicator Variables: Turning Text into Features

Add boolean flag columns to merge with numeric data.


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
features = pd.DataFrame({
    "delivery": commentary,
    "is_boundary": commentary.str.contains('four|six', case=False, regex=True),
    "is_wicket": commentary.str.contains('OUT', regex=False)
})
features
```

Later, aggregate by batter to summarise outcomes per player.
```python
structured = commentary.str.extract(r"(?P<over>\d+\.\d) (?P<bowler>\w+) to (?P<batter>\w+), (?P<action>.+)")
features.join(structured['batter']).groupby('batter')['is_boundary'].mean()
```
