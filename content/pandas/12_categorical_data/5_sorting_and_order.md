# Sorting and Order: Respecting the Batting Line-Up

Ordered categoricals sort according to cricket logic rather than alphabetically.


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
sorted_roles = pd.Series(role_cat).sort_values()
sorted_roles
```

Compare categories directly:
```python
pd.Series(role_cat).cat.as_ordered().loc[lambda s: s >= "finisher"]
```

Use `reorder_categories` when roles change (e.g., moving “all-rounder” ahead of “finisher”).
