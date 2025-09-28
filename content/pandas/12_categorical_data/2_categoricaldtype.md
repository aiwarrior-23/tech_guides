# `CategoricalDtype`: Reusable Definitions Across Matches

Create a `CategoricalDtype` once and apply it to multiple Series.


```python
import pandas as pd

batting_roles = pd.Series(
    ["opener", "opener", "number 3", "finisher", "all-rounder"],
    index=["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    name="role"
)
```

```python
from pandas.api.types import CategoricalDtype

role_type = CategoricalDtype(
    categories=["opener", "number 3", "middle", "finisher", "all-rounder"],
    ordered=True
)
roles = batting_roles.astype(role_type)
```

Share `role_type` across domestic tournaments so every analyst works from identical labels.
