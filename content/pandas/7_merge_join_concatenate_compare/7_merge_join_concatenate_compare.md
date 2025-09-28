# Merge, Join, Concatenate, Compare: Unifying Match Intelligence

Scouting reports come from multiple analysts—batting cards, bowling spells, partnership breakdowns. This chapter shows how to glue them together with pandas so everyone in the dressing room looks at the same truth.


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

