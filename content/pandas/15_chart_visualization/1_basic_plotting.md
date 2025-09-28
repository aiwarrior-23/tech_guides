# Basic Plotting: Bar and Line Charts in One Call

Start with `DataFrame.plot` or `Series.plot` for instant visuals.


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
batting.set_index("player")["runs"].plot(kind="bar", color="#1f77b4", title="Runs by batter")
plt.ylabel("Runs")
plt.tight_layout()
```

Line chart for run rate progression:
```python
rr = pd.Series([7.2, 6.5, 7.0, 8.1], index=[1, 2, 3, 4], name="run_rate")
rr.plot(marker="o", title="Run rate by phase")
plt.xlabel("Phase")
plt.ylabel("Runs per over")
plt.tight_layout()
```
