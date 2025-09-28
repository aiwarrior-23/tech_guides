# `compare()`: Spotting Changes Between Scorecards

Use `DataFrame.compare` to highlight differences between two versions of a table—like the preliminary playing XI vs the final toss result.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul"],
    "runs": [72, 41, 18, 33],
    "balls": [45, 32, 21, 28]
})

bowling = pd.DataFrame({
    "player": ["Bumrah", "Siraj", "Kuldeep"],
    "overs": [10, 8, 10],
    "runs": [42, 55, 47],
    "wickets": [3, 1, 2]
})
```

```python
pre_toss = batting.set_index("player")
post_toss = batting.assign(runs=[70, 44, 22, 28]).set_index("player")
pre_toss.compare(post_toss, align_axis=0)
```

The output shows columns with `_self` and `_other` suffixes, making discrepancies obvious for quick briefings.

Set `keep_shape=True` to retain rows with identical values for documentation, or `keep_equal=True` when you want to show unchanged stats alongside differences.
