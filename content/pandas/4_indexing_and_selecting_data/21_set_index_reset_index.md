# `set_index()` / `reset_index()`: Switching Perspectives

Sometimes you want to group by batting position; other times you need player names as columns. Switching indices keeps both stakeholders happy.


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
reset = innings.reset_index().rename(columns={"index": "player"})
reset.set_index(["batting_pos", "player"], inplace=True)
reset
```

Return to a simple integer index before exporting to CSV or Excel.
```python
reset = reset.reset_index()
```

Use `drop=False` to keep the old index as a column during the switch.
