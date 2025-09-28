# Iterating Through Groups

Loop through grouped data to build tailored summaries or send custom alerts to coaches.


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
for role, data in batting.groupby("role"):
    print(f"
=== {role.upper()} ===")
    print(data[["player", "runs", "balls"]])
```

Keep loops lightweight; prefer vectorised aggregations for heavy calculations.
