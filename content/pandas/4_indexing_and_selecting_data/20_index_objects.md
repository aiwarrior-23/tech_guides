# Index Objects: The Spine of Your Scorebook

Indexes store labels plus metadata. Treat them carefully to keep merges and lookups rock solid.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18],
    "fours": [8, 5, 2, 0, 3, 2],
    "sixes": [2, 2, 0, 0, 1, 1],
    "dismissal": [
        "c Carey b Zampa",
        "b Zampa",
        "lbw Starc",
        "run out",
        "not out",
        "b Hazlewood"
    ],
    "batting_pos": [1, 1, 3, 4, 5, 6]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

```python
idx = innings.index
idx.name = "player"
idx
```

Specialised index types cover common cricket scenarios:
- `pd.RangeIndex` for default numeric runs/overs.
- `pd.MultiIndex.from_product` for over + ball combinations.
- `pd.DatetimeIndex` for timestamped events.

Copy indexes (`idx.copy()`) before modifying to avoid unintentional changes that ripple through dependent DataFrames.
