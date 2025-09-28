# Plot Formatting: Matching Team Branding

Replace default labels and colours with franchise palettes.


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
colors = ["#004C93", "#FF9933", "#004C93", "#FF9933", "#2E8B57"]
ax = batting.plot.bar(x="player", y="runs", color=colors)
ax.set_title("Top-order contribution vs AUS")
ax.set_ylabel("Runs")
ax.set_xlabel("")
ax.spines[["top", "right"]].set_visible(False)
plt.tight_layout()
```

Use `plt.rcParams` or `plt.style.use` at the top of the notebook to ensure consistency across charts.
