# MultiIndex Types: Choosing the Right Backbone

Different cricket analyses call for different index flavours.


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

- **`MultiIndex.from_product`** – for complete grids (every phase × over × ball).
- **`MultiIndex.from_tuples`** – when the feed lists only actual events, e.g., fall-of-wicket log.
- **`MultiIndex.from_frame`** – build from a DataFrame of metadata (venue, innings, player).

```python
from itertools import product

partial = pd.MultiIndex.from_tuples([
    ("Mumbai", 1, "Gill"),
    ("Mumbai", 1, "Rohit"),
    ("Delhi", 2, "Rahul")
], names=["venue", "innings", "player"])
partial
```
Pick the constructor that mirrors your data feed; it saves you painful clean-up later.
