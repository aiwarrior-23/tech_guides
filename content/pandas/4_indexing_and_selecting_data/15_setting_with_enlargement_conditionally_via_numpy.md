# Conditional Enlargement via NumPy: Tackling Corner Cases

For large, conditional assignments, let NumPy handle the vectorised logic, then drop the result back into pandas.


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
import numpy as np

strike_rate = innings["runs"] / innings["balls"] * 100
innings["role_tag"] = np.where(strike_rate >= 140, "power-hitter", "anchor")
innings
```
`np.where` returns a NumPy array, and pandas enlarges the DataFrame to hold the new column in one shot.

For more than two outcomes, consider `np.select` with multiple conditions and choices.
