# Splitting an Object into Groups

Define groups using categorical columns or custom functions.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "role": ["opener", "opener", "number 3", "finisher", "all-rounder"],
    "runs": [72, 41, 18, 33, 27],
    "balls": [45, 32, 21, 28, 18],
    "sixes": [2, 2, 0, 1, 1]
})
```

```python
groups = batting.groupby("role")
list(groups.groups.keys())
```

Multiple keys create hierarchical groups:
```python
batting.assign(phase=["PP", "PP", "PP", "Death", "Death"]).groupby(["phase", "role"])
```
