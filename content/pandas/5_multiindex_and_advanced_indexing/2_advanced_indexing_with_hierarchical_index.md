# Advanced Indexing with MultiIndex: Precise Drill-Downs

Use tuples to target specific levels, or slices for grouped selections.


```python
import pandas as pd

balls = pd.DataFrame({
    "runs_off_bat": [0, 1, 4, 0, 6, 2, 1, 0, 4, 1, 0, 2],
    "extras": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0],
    "bowler": [
        "Starc", "Starc", "Starc", "Starc", "Starc", "Starc",
        "Hazlewood", "Hazlewood", "Hazlewood", "Hazlewood", "Hazlewood", "Hazlewood"
    ],
    "batter": [
        "Rohit", "Rohit", "Rohit", "Rohit", "Rohit", "Rohit",
        "Gill", "Gill", "Gill", "Gill", "Gill", "Gill"
    ]
})
balls.index = pd.MultiIndex.from_product(
    [["Powerplay 1"], [1, 2], [1, 2, 3, 4, 5, 6]],
    names=["phase", "over", "ball"]
)
```

```python
# Specific ball
balls.loc[("Powerplay 1", 2, 4)]

# All balls from over 1
balls.loc[("Powerplay 1", 1)]

# Slice across phases and overs
def powerplay_slice(df):
    return df.loc[("Powerplay 1", slice(1, 2), slice(None)), :]

powerplay_slice(balls)
```

Use `.xs` (cross section) to pull all deliveries from a certain ball number regardless of over:
```python
balls.xs(3, level="ball")
```
Add `drop_level=False` to retain the level for downstream merges.
