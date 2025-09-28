# Working with Categories: Adding, Removing, Renaming

Categories can evolve—impact subs introduce new roles. Manage them without recreating Series.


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
series.cat.add_categories(["impact-sub"], inplace=True)
series.cat.rename_categories(lambda x: x.replace('_', ' '), inplace=True)
series
```

Remove unused categories after filtering:
```python
powerplay = series[series == "opener"].cat.remove_unused_categories()
```
