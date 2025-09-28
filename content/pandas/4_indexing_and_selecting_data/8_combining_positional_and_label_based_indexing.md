# Combining Positional and Label-Based Indexing: Precision Selections

Some tasks need labels on one axis and positions on the other. Chain your calls to stay explicit.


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
# Start with label selection, then trim columns by position
gill_slice = innings.loc[["Gill"], :].iloc[:, :3]

# Or slice columns first, then pick labels
strike_cols = innings.iloc[:, :4]
strike_cols.loc[["Gill", "Rohit"]]
```
Explain your intent in comments so teammates understand which axis uses labels versus integers.
