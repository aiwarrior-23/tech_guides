# Comparisons: Filtering by Ordered Roles

Ordered categoricals support `<`, `>=`, etc.


```python
import pandas as pd

batting_roles = pd.Series(
    ["opener", "opener", "number 3", "finisher", "all-rounder"],
    index=["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    name="role"
)
```


```python
role_cat = pd.Categorical(
    batting_roles,
    categories=["opener", "number 3", "middle", "finisher", "all-rounder"],
    ordered=True
)
```

```python
series = pd.Series(role_cat)
series[series >= "finisher"]  # finishers and all-rounders
```

This is safer than manual lists, and the comparison logic documents the intended hierarchy.
