# Returning a View vs a Copy: Avoid the SettingWithCopy Run-Out

When pandas slices data, you might get a view (linked to the original) or a copy. Writing to a view triggers the infamous `SettingWithCopyWarning`. Understand the difference to keep edits intentional.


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

### Risky chain assignment
```python
slice_df = innings[innings["runs"] > 30]
slice_df["strike_rate"] = slice_df["runs"] / slice_df["balls"] * 100
```
The warning hints that `slice_df` may be a view; the assignment might never reach `innings`.

### Safe alternatives
```python
slice_df = innings[innings["runs"] > 30].copy()
slice_df["strike_rate"] = slice_df["runs"] / slice_df["balls"] * 100
```

Or write back via `.loc` to target the original DataFrame:
```python
mask = innings["runs"] > 30
innings.loc[mask, "strike_rate"] = innings.loc[mask, "runs"] / innings.loc[mask, "balls"] * 100
```
Whenever you see the warning, pause and restructure the assignment—better to lose a second now than deliver wrong numbers to the captain.
