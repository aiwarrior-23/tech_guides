# `pivot()` and `pivot_table()`: Summaries in a Single Line

`pivot` reshapes tidy data into a table of your choosing. `pivot_table` adds aggregation when duplicates exist.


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
runs_per_over = ball_log.pivot_table(index="over", values="runs", aggfunc="sum")
runs_per_over
```

Create a batter-by-over matrix for analysts:
```python
bat_over = ball_log.pivot_table(index="over", columns="batter", values="runs", aggfunc="sum", fill_value=0)
bat_over
```

`pivot` (without `_table`) works when the combination of keys is unique:
```python
unique_balls = ball_log.assign(label=lambda df: df["batter"] + " (" + df["runs"].astype(str) + ")")
unique_balls.pivot(index="over", columns="ball", values="label")
```
