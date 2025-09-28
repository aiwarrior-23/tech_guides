# Sorting a MultiIndex: Keeping Scoreboards Tidy

Sorted indexes make slicing faster and more intuitive. Ensure levels appear in the order you analyse them (phase → over → ball).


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
balls = balls.sort_index()
```

Need a different ordering? Swap levels first:
```python
balls_swapped = balls.swaplevel("over", "ball").sort_index()
```

Sort within a level:
```python
balls.sort_index(level="ball", ascending=False).head()
```

Always sort after concatenating multiple matches to maintain consistent navigation in dashboards.
