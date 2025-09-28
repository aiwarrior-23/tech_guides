# Detecting Duplicate Labels: Quick Quality Checks

Use `.index.is_unique` and `.index.duplicated()` to spot problems early.


```python
import pandas as pd

scores = pd.DataFrame({
    "player": ["Gill", "Gill", "Rahul"],
    "runs": [72, 10, 33],
    "balls": [45, 6, 28]
}).set_index("player")
```

```python
scores.index.is_unique
scores.index.duplicated(keep=False)
```

Convert to a Series for red-flag reporting:
```python
pd.Series(scores.index).value_counts()[lambda s: s > 1]
```

Run these checks after concatenating squad lists from different analysts.
