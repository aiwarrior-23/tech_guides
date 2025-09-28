# Object Creation: From Raw Strings to Categoricals

Convert repetitive strings into a categorical column.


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
role_cat
```

Attach to a DataFrame:
```python
cards = pd.DataFrame({"role": role_cat})
```

Specify categories upfront to prevent typos and to ensure consistent ordering across notebooks.
