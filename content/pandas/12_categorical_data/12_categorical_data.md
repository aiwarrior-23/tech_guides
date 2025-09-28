# Categorical Data: Locking In Cricket Taxonomies

Batting roles, venues, dismissal modes—many cricket attributes come from fixed vocabularies. pandas categoricals store them efficiently, enforce valid values, and provide ordered comparisons.


```python
import pandas as pd

batting_roles = pd.Series(
    ["opener", "opener", "number 3", "finisher", "all-rounder"],
    index=["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    name="role"
)
```

