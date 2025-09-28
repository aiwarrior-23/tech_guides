# Object Creation: Drafting the Squad Sheet

Before any analysis begins, we need a tidy squad sheet. pandas creates two main objects:

- **Series** – a single column with an index (think: runs scored by each batter).
- **DataFrame** – a table with multiple columns (think: the entire innings summary).

```python
import pandas as pd

# Individual player scores – like jotting down runs in the scorer's book
runs = pd.Series(
    [72, 41, 18, 0, 33, 27],
    index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"],
    name="runs"
)
print(runs)
```

```python
Gill      72
Rohit     41
Virat     18
Iyer       0
Rahul     33
Hardik    27
Name: runs, dtype: int64
```

To expand the view, create a `DataFrame` that tracks more detail per batter.

```python
innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18],
    "fours": [8, 5, 2, 0, 3, 2],
    "sixes": [2, 2, 0, 0, 1, 1],
    "dismissal": ["c †Carey", "b Zampa", "lbw Starc", "run out", "not out", "b Hazelwood"],
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
innings
```

You can also build DataFrames from lists of dictionaries—handy when parsing JSON feeds.

```python
balls = [
    {"over": 1, "ball": 1, "bowler": "Starc", "batter": "Rohit", "runs_off_bat": 4},
    {"over": 1, "ball": 2, "bowler": "Starc", "batter": "Rohit", "runs_off_bat": 0},
]
score_by_ball = pd.DataFrame(balls)
score_by_ball
```

### Quick tips

- Always label columns clearly (`runs`, `balls`, `dismissal`). Clear headers save minutes when the skipper wants a stat mid-innings.
- Use the index for natural labels (player names, over numbers). It becomes your go-to for selection later.
- Keep raw data creation code together—makes it simple to rerun if you receive an updated feed after the innings ends.
