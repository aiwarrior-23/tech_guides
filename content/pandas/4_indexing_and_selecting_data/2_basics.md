# Basics: Quick Drills Before the Big Chase

Start every notebook by confirming the index and columns behave exactly how the scorecard dictates.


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

### Inspect the index and columns
```python
innings.index
innings.columns
```
Player names form the index—ideal for `.loc`—while the columns cover each scoring metric.

### Reset and set index
```python
card = innings.reset_index().rename(columns={"index": "player"})
card.set_index("player", inplace=True)
```
Switch between labelled and positional views depending on the question a coach asks.

### Straightforward slices
```python
innings["runs"]          # single column
innings.loc["Gill"]       # row by player
innings.iloc[2]           # row by position
```

### Alignment matters
```python
extra_runs = pd.Series({"Gill": 5, "Rahul": 7})
innings["runs"] + extra_runs
```
Series align by labels, so unmatched entries become `NaN`. It’s a safety net that exposes incomplete feeds.
