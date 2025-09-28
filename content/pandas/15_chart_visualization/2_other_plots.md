# Other Plot Types: Stacked, Area, Scatter

`plot(kind=...)` unlocks multiple chart types.


```python
import pandas as pd
import matplotlib.pyplot as plt

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "runs": [72, 41, 18, 33, 27],
    "balls": [45, 32, 21, 28, 18],
    "fours": [8, 5, 2, 3, 2],
    "sixes": [2, 2, 0, 1, 1]
})
```

```python
batting.set_index("player")[["fours", "sixes"]].plot(kind="bar", stacked=True, title="Boundary mix")
plt.ylabel("Count")
plt.tight_layout()
```

Scatter plot to compare runs vs balls:
```python
batting.plot.scatter(x="balls", y="runs", s=batting["sixes"] * 200, title="Impact vs workload")
plt.tight_layout()
```

Area chart for cumulative runs:
```python
batting["cum_runs"] = batting["runs"].cumsum()
batting.plot.area(x="player", y="cum_runs", alpha=0.4)
plt.tight_layout()
```
