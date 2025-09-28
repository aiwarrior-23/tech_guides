# `stack()` / `unstack()`: Flipping Between Series and DataFrame Views

Stacking turns columns into index levels; unstacking does the reverse. Use them to toggle between broadcaster-friendly tables and machine-friendly Series.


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
per_over = ball_log.pivot_table(index="over", columns="batter", values="runs", aggfunc="sum", fill_value=0)
stacked = per_over.stack()
stacked.head()

# Return to wide form
stacked.unstack()
```

You can stack selective levels:
```python
stacked_level = per_over.stack(level="batter")
```
Useful when feeding data to advanced visualisations that expect long-form input.
