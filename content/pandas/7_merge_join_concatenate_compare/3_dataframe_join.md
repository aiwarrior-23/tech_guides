# `DataFrame.join()`: Fast Column Joins on the Index

When your key is already the index, `join` makes merges concise.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul"],
    "runs": [72, 41, 18, 33],
    "balls": [45, 32, 21, 28]
})

bowling = pd.DataFrame({
    "player": ["Bumrah", "Siraj", "Kuldeep"],
    "overs": [10, 8, 10],
    "runs": [42, 55, 47],
    "wickets": [3, 1, 2]
})
```

```python
batting_indexed = batting.set_index("player")
role_info = pd.DataFrame({"role": ["opener", "opener", "number 3", "finisher"]}, index=["Gill", "Rohit", "Virat", "Rahul"])

batting_indexed.join(role_info)
```

Join multiple tables at once:
```python
fitness = pd.DataFrame({"fitness": ["green", "yellow", "green", "green"]}, index=role_info.index)
summary = batting_indexed.join([role_info, fitness])
summary
```

Use `lsuffix` / `rsuffix` to distinguish overlapping column names.
