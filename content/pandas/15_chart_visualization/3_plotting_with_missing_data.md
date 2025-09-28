# Plotting with Missing Data: Avoiding Gaps on Screen

Missing values produce breaks in lines. Fill or drop thoughtfully depending on the story.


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
run_rate = pd.Series([7.2, None, 6.8, 7.5], index=[10, 20, 30, 40])
run_rate.plot(marker="o", title="Run rate (raw)")
plt.tight_layout()
```

Forward-fill for smoother output:
```python
run_rate.ffill().plot(marker="o", title="Run rate (ffill)")
plt.tight_layout()
```

Annotate missing points instead of hiding them when transparency matters.
