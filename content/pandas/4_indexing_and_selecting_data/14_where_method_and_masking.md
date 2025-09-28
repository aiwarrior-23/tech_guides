# The `where()` Method and Masking: Gentle Corrections

`where` keeps values that meet a condition and substitutes for the rest—perfect for preparing a broadcast graphic that highlights aggressive batters.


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
strike_rate = innings["runs"] / innings["balls"] * 100
highlight = strike_rate.where(strike_rate >= 140, other=0)
highlight
```

`mask` is the inverse, replacing values that meet the condition.
```python
low_intent = strike_rate.mask(strike_rate >= 140, other=-1)
low_intent
```
The index stays untouched, so you can bolt the results onto the original DataFrame without losing alignment.
