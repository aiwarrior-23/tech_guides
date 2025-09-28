# Describing Categoricals: Summary Stats with Meaning

Categoricals respond well to `describe`, frequency counts, and unique values.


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
role_cat.describe()
pd.Series(role_cat).value_counts()
```

`codes` reveal integer representations, which help when storing categories compactly:
```python
pd.Series(role_cat).cat.codes
```
