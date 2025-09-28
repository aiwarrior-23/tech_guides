# Missing Data in Categoricals: Using `<NA>` Instead of “Unknown” Strings

Categoricals can include `pd.NA` without costing memory.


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
series.loc["Virat"] = pd.NA
series
```

`cat.add_categories(["unknown"])` gives you a placeholder label when required for reporting. Decide on one approach and stick with it for consistency.
