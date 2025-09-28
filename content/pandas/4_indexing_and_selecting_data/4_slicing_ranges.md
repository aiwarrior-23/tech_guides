# Slicing Ranges: Overs and Partnerships at a Glance

Slices focus on a specific phase—powerplay, middle overs, or finishers closing the chase.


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

### Slice by labels
```python
innings.loc["Gill":"Virat"]  # inclusive of both ends
```
Label slices include the stop value, mirroring how you’d quote overs 1 through 6 inclusive.

### Slice by integer position
```python
innings.iloc[1:4]  # Rohit, Virat, Iyer
```
`.iloc` follows Python’s half-open convention (stop value excluded).

### Slice columns alongside rows
```python
innings.loc[:, "runs":"sixes"]
```
Perfect for handing the graphics team just the run contributions.
