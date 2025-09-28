# The `query()` Method: Analyst-Friendly Filtering Strings

`query` expresses filters as strings—great for on-the-fly tweaks during a strategy meeting.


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
innings.query('runs >= 40 and batting_pos <= 3')
```

Reference Python variables by prefixing them with `@`.
```python
threshold = 140
innings.query('runs / balls * 100 >= @threshold')
```
Because `query` uses pandas’ expression engine, it handles column names with spaces by surrounding them in backticks.
