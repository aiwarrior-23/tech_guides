# `merge()`: Aligning Data by Player Keys

`merge` matches rows on one or more columns—perfect for attaching role descriptions, fitness reports, or milestone counts to a batting card.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul"],
    "runs": [72, 41, 18, 33],
    "balls": [45, 32, 21, 28]
})

bowling = pd.DataFrame({
    "player": ["Bumrah", "Siraj", "Kuldeep"],
    "overs": [10, 8, 10],
    "runs": [42, 55, 47],
    "wickets": [3, 1, 2]
})
```


```python
partnerships = pd.DataFrame({
    "player": ["Gill", "Gill", "Rahul"],
    "partner": ["Rohit", "Virat", "Hardik"],
    "runs": [88, 35, 52]
})

milestones = pd.DataFrame({
    "player": ["Gill", "Rahul", "Hardik"],
    "fifties": [12, 6, 8]
})
```

```python
merged = batting.merge(milestones, on="player", how="left")
merged
```

Change `how` depending on the story:
- `inner`: intersection (players present in both tables).
- `left`: keep batting as the source of truth and pull extras when available.
- `outer`: keep everyone, useful when reconciling two squads.

Merge on multiple keys when names repeat across contexts:
```python
ratios = batting.merge(partnerships, on=["player"], suffixes=("_innings", "_partnership"))
```
