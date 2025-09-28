# Filling Missing Data: Smart Imputations for Match Analytics

Choose fill strategies based on context.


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
# Replace missing balls with average for similar players
mean_balls = scorecard["balls"].mean()
scorecard["balls"].fillna(mean_balls, inplace=True)

# Fill text columns with placeholders
scorecard["dismissal"] = scorecard["dismissal"].fillna("not recorded")
```

Forward/backward fill when data is sequential:
```python
run_rate = pd.Series([7.2, None, None, 6.8]).ffill()
```

Use `fillna(method="ffill", limit=1)` to prevent overfilling across long gaps.
