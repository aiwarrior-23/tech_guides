# Calculations with Missing Data: Accurate Aggregations

Most pandas reductions skip missing values by default.


```python
import pandas as pd
import numpy as np

scorecard = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "runs": [72, 41, np.nan, 33, 27],
    "balls": [45, 32, 21, np.nan, 18],
    "dismissal": ["c Carey", "b Zampa", "lbw Starc", "not out", None]
})
```

```python
scorecard["runs"].sum()         # ignores NaN
scorecard.mean(numeric_only=True)
```

Control behaviour with `skipna=False` when you want to surface incomplete entries:
```python
scorecard["runs"].sum(skipna=False)
```

Use `count()` (non-missing) vs `size` (including missing) to show data completeness in reports.
