# Filtration: Removing Groups That Don’t Meet Criteria

`filter` drops whole groups based on a condition.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "role": ["opener", "opener", "number 3", "finisher", "all-rounder"],
    "runs": [72, 41, 18, 33, 27],
    "balls": [45, 32, 21, 28, 18],
    "sixes": [2, 2, 0, 1, 1]
})
```

```python
qualified = batting.groupby("role").filter(lambda grp: grp["runs"].sum() > 50)
qualified
```

Use it when you only want roles with enough sample size before presenting comparisons.
