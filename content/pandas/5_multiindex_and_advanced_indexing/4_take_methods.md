# `take` Methods: Lightning-Fast Positional Grabs

When performance matters—say, replaying only the final two balls—`DataFrame.take` and `Index.take` pull rows by integer position without label lookups.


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
# last two balls of the phase
balls.take([-2, -1])

# First ball of each over via index level positions
over_index = balls.index.get_level_values("ball")
balls.take((over_index == 1).nonzero()[0])
```

`take` skips safety checks (no alignment), so use it when you already know the positions you want.
