# Duplicate Data: Catching Double Entries Before the Toss

Multiple scorers or malformed feeds can duplicate rows. Detect them early to keep aggregates honest.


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
faulty = innings.reset_index().rename(columns={"index": "player"})
faulty = pd.concat([faulty, faulty.iloc[[0]]], ignore_index=True)

faulty.duplicated(subset=["player", "runs", "balls"])
```

Remove duplicates once reviewed.
```python
clean = faulty.drop_duplicates(subset=["player", "runs", "balls"], keep="first")
```

Use `duplicated(keep=False)` to flag all duplicate appearances when you want to audit them manually.
