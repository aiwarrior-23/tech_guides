# `factorize()`: Converting Categories to Integer Codes

Assign numeric ids to categorical values for fast joins or algorithms that expect integers.


```python
import pandas as pd

ball_log = pd.DataFrame({
    "over": [1, 1, 1, 2, 2, 2, 3, 3, 3],
    "ball": [1, 2, 3, 1, 2, 3, 1, 2, 3],
    "batter": ["Rohit", "Rohit", "Rohit", "Gill", "Gill", "Gill", "Virat", "Virat", "Virat"],
    "runs": [1, 0, 4, 2, 1, 0, 0, 6, 1]
})

batting = pd.DataFrame({
    "player": ["Rohit", "Gill", "Virat", "Rahul"],
    "runs": [41, 72, 18, 33],
    "balls": [32, 45, 21, 28],
    "fours": [5, 8, 2, 3],
    "sixes": [2, 2, 0, 1]
})
```

```python
codes, uniques = pd.factorize(batting["player"])
list(zip(batting["player"], codes))
```

`factorize` preserves order of appearance; use `sort=True` if alphabetical ordering suits downstream processing.
