# Selecting a Group

Use `get_group` for ad hoc inspection.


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
batting.groupby("role").get_group("opener")
```

Works with multiple keys too:
```python
multi = batting.assign(phase=["PP", "PP", "PP", "Death", "Death"]).groupby(["phase", "role"])
multi.get_group(("PP", "opener"))
```
