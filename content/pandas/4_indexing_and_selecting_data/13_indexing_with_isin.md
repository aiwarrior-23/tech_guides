# Indexing with `isin`: Cross-Referencing Squad Lists

When selectors hand you a shortlist, `isin` checks membership quickly.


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
shortlist = ["Gill", "Rahul", "Hardik"]
innings[innings.index.isin(shortlist)]
```

Columns work too.
```python
bowled = {"b Zampa", "b Hazlewood"}
innings[innings["dismissal"].isin(bowled)]
```
Use `~` to show who remains available after resting key players.
