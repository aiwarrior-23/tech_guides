# `dict`-like `get()` Method: Safe Lookups in Live Demos

`get` fetches columns without raising errors when they’re missing—ideal when sharing notebooks with analysts who may load trimmed datasets.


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
innings.get("strike_rate")               # None unless column already exists
innings.get("strike_rate", default=pd.Series(0, index=innings.index))
```

Series also support `.get` via `.loc` objects.
```python
runs = innings["runs"]
runs.get("Gill", default=0)
```
These guardrails keep dashboards alive even if optional data (like `strike_rate`) hasn’t been computed yet.
