# Selection by Callable: Dynamic Filters for Live Queries

Dashboards often reuse the same selection logic—callables keep filters tidy.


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
def power_hitters(df):
    strike_rate = df["runs"] / df["balls"] * 100
    return strike_rate >= 150

innings.loc[power_hitters]
```
The function receives the entire DataFrame, letting you build complex logic once and reuse it wherever the analyst needs it.
