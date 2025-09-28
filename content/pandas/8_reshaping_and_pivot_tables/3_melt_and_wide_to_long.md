# `melt()` / `wide_to_long()`: Creating Tidy Long Format

Long format streamlines plotting libraries and machine learning pipelines.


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
long = batting.melt(id_vars="player", value_vars=["runs", "balls", "fours", "sixes"], var_name="metric", value_name="value")
long.head()
```

`wide_to_long` handles column name patterns like `runs_1st`, `runs_2nd`:
```python
split_scores = pd.DataFrame({
    "player": ["Gill", "Rohit"],
    "runs_powerplay": [32, 28],
    "runs_middle": [25, 9],
    "runs_death": [15, 4]
})

pd.wide_to_long(split_scores, stubnames="runs", i="player", j="phase", sep="_")
```

Renaming `phase` values (e.g., map numbers to `powerplay/middle/death`) makes the output narration-ready.
