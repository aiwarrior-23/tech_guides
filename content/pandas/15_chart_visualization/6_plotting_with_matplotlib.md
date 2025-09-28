# Working Directly with Matplotlib: Full Control

Use pandas to prepare data, then hand it to Matplotlib for fine-grained customisation.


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
fig, ax = plt.subplots(figsize=(6,4))
ax.bar(batting["player"], batting["runs"], color="#1f77b4")
for idx, value in enumerate(batting["runs"]):
    ax.text(idx, value + 1, f"{value}", ha="center")
ax.set_title("Runs by batter")
ax.set_ylabel("Runs")
plt.tight_layout()
```

This combination ensures clean data handling with pandas and publish-ready graphics via Matplotlib.
