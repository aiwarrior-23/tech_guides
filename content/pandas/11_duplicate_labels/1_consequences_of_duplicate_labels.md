# Consequences of Duplicate Labels: Ambiguous Lookups

Duplicate index labels can silently duplicate rows in merges or return multiple hits for a single `.loc` query.


```python
import pandas as pd

scores = pd.DataFrame({
    "player": ["Gill", "Gill", "Rahul"],
    "runs": [72, 10, 33],
    "balls": [45, 6, 28]
}).set_index("player")
```

```python
scores.loc["Gill"]  # returns two rows
```

A downstream `.at` assignment now fails because the label isn’t unique. Groupby aggregations may double-count players if duplicates represent accidental entries rather than intentional splits.
