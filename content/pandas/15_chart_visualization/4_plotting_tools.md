# Plotting Tools: Axes Management and Reuse

Capture the Axes object for further tweaks.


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
ax = batting.set_index("player")["runs"].plot(kind="bar")
ax.set_ylabel("Runs")
ax.axhline(50, color="red", linestyle="--", label="Fifty")
ax.legend()
plt.tight_layout()
```

For multiple subplots:
```python
fig, axes = plt.subplots(1, 2, figsize=(10,4))
batting.plot.bar(x="player", y="runs", ax=axes[0], title="Runs")
batting.plot.bar(x="player", y="balls", ax=axes[1], title="Balls")
plt.tight_layout()
```
