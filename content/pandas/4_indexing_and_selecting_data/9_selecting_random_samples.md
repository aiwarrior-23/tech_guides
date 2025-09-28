# Selecting Random Samples: Simulating Match Scenarios

Random sampling helps create super-over simulations or select drills for the next practice.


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
innings.sample(2, random_state=42)
```
`random_state` keeps the pick reproducible when coaches revisit your notebook.

### Weighted sampling
```python
prob = innings["runs"] / innings["runs"].sum()
innings.sample(1, weights=prob)
```
Here the batter responsible for more runs is more likely to be selected—a natural fit for modelling strike-rotation risk.
