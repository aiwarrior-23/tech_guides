# Transformation: Keeping Original Shape with Group Logic

`transform` returns a Series aligned to the original data—useful for normalising within groups.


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
batting["role_avg_runs"] = batting.groupby("role")["runs"].transform("mean")
batting["runs_above_role_avg"] = batting["runs"] - batting["role_avg_runs"]
```

Great for spotting who outperformed their peer group.
