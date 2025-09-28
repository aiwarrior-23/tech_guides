# Extracting Substrings: Pulling Bowlers, Batters, Shot Types

Use `str.extract` with regex groups to create structured columns.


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
pattern = r"(?P<over>\d+\.\d) (?P<bowler>\w+) to (?P<batter>\w+), (?P<action>.+)"
structured = commentary.str.extract(pattern)
structured
```

Leverage named groups (`?P<name>`) so the resulting DataFrame has meaningful column names.
