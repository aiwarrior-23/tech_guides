# Aggregation: Crunching Numbers per Role

Aggregate using built-in functions or named tuples.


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
summary = (batting.groupby("role")
           .agg(total_runs=("runs", "sum"),
                average_sr=("runs", lambda s: (s.sum() / batting.loc[s.index, "balls"].sum()) * 100),
                max_sixes=("sixes", "max")))
summary
```

Named aggregations keep column names readable in reports.
