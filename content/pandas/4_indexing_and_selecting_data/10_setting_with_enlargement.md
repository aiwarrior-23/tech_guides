# Setting with Enlargement: Adding New Entries Mid-Innings

As the innings evolves, you might append fresh data (impact sub, concussion replacement). pandas enlarges the DataFrame automatically when you assign new columns or rows.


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

### New columns on the fly
```python
innings["strike_rate"] = innings["runs"] / innings["balls"] * 100
```

### Add a substitute batter
```python
innings.loc["Samson"] = {
    "runs": 12,
    "balls": 10,
    "fours": 1,
    "sixes": 0,
    "dismissal": "not out",
    "batting_pos": 7,
    "strike_rate": 120
}
```
After enlarging, sort by `batting_pos` to keep the scorecard tidy.
