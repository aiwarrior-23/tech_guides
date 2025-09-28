# `cut()`: Bucketising Run Rates and Strike Rates

Bin continuous values into categories for easier storytelling.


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
strike_rate = batting["runs"] / batting["balls"] * 100
bands = pd.cut(strike_rate, bins=[0, 100, 140, 200], labels=["anchoring", "balanced", "explosive"])
bands
```

Add the bands back to the DataFrame for grouped analysis:
```python
batting.assign(strike_rate=strike_rate, intent=bands).groupby("intent")["runs"].mean()
```
