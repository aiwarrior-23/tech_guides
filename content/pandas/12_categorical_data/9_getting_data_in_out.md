# Getting Data In/Out: Preserving Categories Across Formats

CSV and JSON don’t store category metadata. Save category info separately or pick formats that retain types.


```python
import pandas as pd

batting_roles = pd.Series(
    ["opener", "opener", "number 3", "finisher", "all-rounder"],
    index=["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    name="role"
)
```

```python
cards = pd.DataFrame({"player": batting_roles.index, "role": pd.Categorical(role_cat)})
cards.to_parquet("exports/roles.parquet")  # keeps dtype
```

When reloading from CSV, reconstruct:
```python
reloaded = pd.read_csv("exports/roles.csv")
reloaded["role"] = reloaded["role"].astype(role_type)
```

Parquet/Feather maintain categoricals natively—prefer them for long-term storage.
