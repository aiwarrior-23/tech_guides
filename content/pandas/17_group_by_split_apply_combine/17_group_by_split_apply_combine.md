# GroupBy: Split-Apply-Combine for Cricket Analytics

GroupBy splits data into logical units (powerplay, middle order), applies calculations, and combines results. It’s the backbone for dashboards that compare roles, partnerships, or over phases.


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

