# Operations: Grouping and Aggregating with Categoricals

Categoricals play nicely with groupby and pivot operations.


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
runs = pd.Series([72, 41, 18, 33, 27], index=batting_roles.index)
summary = runs.groupby(role_cat).agg(["count", "mean"])
summary
```

Categories also reduce memory usage, which helps when grouping millions of row-level events by venue.
