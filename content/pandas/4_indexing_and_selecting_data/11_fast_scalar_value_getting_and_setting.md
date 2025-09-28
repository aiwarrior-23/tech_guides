# Fast Scalar Value Getting and Setting: Dotting i’s Before Broadcasting

When you need one specific cell—perhaps to fix a typo before the scoreboard goes live—`.at` and `.iat` are faster and clearer than slicing.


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
# Read
innings.at["Gill", "runs"]
innings.iat[0, 1]

# Update
innings.at["Iyer", "runs"] = 5
innings.iat[3, 1] = 6
```
These methods skip index alignment overhead, making them ideal for last-minute amendments.
