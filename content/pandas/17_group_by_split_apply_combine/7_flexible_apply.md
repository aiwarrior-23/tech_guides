# Flexible `apply`: Custom Logic per Group

`apply` passes each group DataFrame to a function, giving full flexibility.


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
def finisher_report(df):
    return pd.Series({
        'players': ', '.join(df['player']),
        'avg_sr': (df['runs'].sum() / df['balls'].sum()) * 100
    })

batting.groupby("role").apply(finisher_report)
```

`apply` is slower than pure aggregations; reserve it for complex logic.
