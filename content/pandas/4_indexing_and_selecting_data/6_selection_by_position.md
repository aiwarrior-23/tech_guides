# Selection by Position: `.iloc` When You Think in Batting Order

Sometimes you just need “top three” or “last pair”—no names required. `.iloc` ignores labels and treats the scorecard like a list.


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
innings.iloc[0]      # opener
innings.iloc[[0, 4]] # opener + finisher
innings.iloc[:3, :3] # top order with runs/balls/fours
```
Use positional access when the index is temporary (say, after merging with another dataset) but the batting order still has meaning.
