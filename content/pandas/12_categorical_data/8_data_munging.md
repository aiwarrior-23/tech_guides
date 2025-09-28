# Data Munging: Combining Categorical Columns Safely

When merging or concatenating DataFrames, ensure categorical dtypes align to avoid unexpected category unions.


```python
import pandas as pd

batting_roles = pd.Series(
    ["opener", "opener", "number 3", "finisher", "all-rounder"],
    index=["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    name="role"
)
```

```python
match1 = pd.DataFrame({"player": ["Gill", "Rohit"], "role": batting_roles.iloc[:2].astype("category")})
match2 = pd.DataFrame({"player": ["Rahul"], "role": pd.Categorical(["finisher"])})
combined = pd.concat([match1, match2], ignore_index=True)
combined["role"] = combined["role"].astype(match1["role"].dtype)
```

Use `astype(role_type)` after merges to restore ordering.
