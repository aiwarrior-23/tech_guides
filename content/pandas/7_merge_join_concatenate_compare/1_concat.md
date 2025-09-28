# `concat()`: Stitching Scorecards Top-to-Tail

`pd.concat` stacks DataFrames vertically or horizontally without trying to match columns. Use it to combine first-innings and second-innings scorecards quickly.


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
first_innings = batting
second_innings = batting.assign(match="2nd ODI")
full = pd.concat([first_innings, second_innings], ignore_index=True, keys=["1st ODI", "2nd ODI"])
full
```

Concatenate columns side by side by using `axis=1`:
```python
batting_numbers = batting[["player", "runs"]]
strike_rates = pd.DataFrame({"strike_rate": batting["runs"] / batting["balls"] * 100})
pd.concat([batting_numbers, strike_rates], axis=1)
```

Add `keys` to create a MultiIndex when stacking multiple tournaments.
