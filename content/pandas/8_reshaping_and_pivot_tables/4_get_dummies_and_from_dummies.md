# `get_dummies()` / `from_dummies()`: Encoding Batting Roles

Convert categories into indicator columns for modelling or quick counts, then convert them back when you’re done.


```python
import pandas as pd

ball_log = pd.DataFrame({
    "over": [1, 1, 1, 2, 2, 2, 3, 3, 3],
    "ball": [1, 2, 3, 1, 2, 3, 1, 2, 3],
    "batter": ["Rohit", "Rohit", "Rohit", "Gill", "Gill", "Gill", "Virat", "Virat", "Virat"],
    "runs": [1, 0, 4, 2, 1, 0, 0, 6, 1]
})

batting = pd.DataFrame({
    "player": ["Rohit", "Gill", "Virat", "Rahul"],
    "runs": [41, 72, 18, 33],
    "balls": [32, 45, 21, 28],
    "fours": [5, 8, 2, 3],
    "sixes": [2, 2, 0, 1]
})
```

```python
roles = pd.Series(["opener", "opener", "number_3", "finisher"], index=batting["player"])
role_flags = pd.get_dummies(roles)
role_flags
```

Later, reconstruct the labels:
```python
pd.from_dummies(role_flags)
```

Use prefixes (`prefix="role"`) when combining multiple categorical encodings to avoid collisions.
