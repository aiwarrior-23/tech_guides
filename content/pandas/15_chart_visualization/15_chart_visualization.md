# Chart Visualisation: Fast Graphics for the Broadcast Truck

When the producer wants visuals now, pandas charts turn tables into Matplotlib figures with minimal code. Use them for quick checks before handing data to design teams.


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

```
plt.style.use("seaborn-v0_8")
```
