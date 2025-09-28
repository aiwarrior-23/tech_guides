# Selection by Label: `.loc` as the Skipper’s Command

Labels tie directly to cricket concepts—player names, over numbers. `.loc` keeps selections readable for analysts and coaches alike.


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

### Single label
```python
innings.loc["Rahul"]
```
Returns a Series across all columns for the finisher.

### Lists of labels
```python
innings.loc[["Gill", "Rahul"], ["runs", "balls"]]
```
Pulls the pair who anchored the chase and the finish.

### Conditional label selection
```python
mask = innings["runs"] >= 30
innings.loc[mask, ["runs", "balls", "dismissal"]]
```
Combining boolean masks with `.loc` keeps code explicit—ideal for notebooks you share with the analytics crew.

### Aligning with supplementary data
```python
roles = pd.Series({"Gill": "opener", "Rohit": "opener", "Rahul": "finisher"}, name="role")
innings.loc[roles.index].assign(role=roles)
```
Using shared labels keeps merges tight.
