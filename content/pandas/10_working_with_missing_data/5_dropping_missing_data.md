# Dropping Missing Data: Knowing When to Trim Rows

`dropna` removes rows/columns with gaps—useful when crafting final broadcasting tables.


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
clean = scorecard.dropna(subset=["runs", "balls"])
clean
```

Drop columns that lack key info:
```python
scorecard.dropna(axis=1, thresh=4)  # keep columns with ≥4 non-missing entries
```

Always log which rows you dropped so analysts know what was excluded.
