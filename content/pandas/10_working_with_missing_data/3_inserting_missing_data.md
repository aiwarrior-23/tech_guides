# Inserting Missing Data: Marking Unknowns Clearly

When data is unavailable, insert `pd.NA` rather than magic numbers.


```python
import pandas as pd
import numpy as np

scorecard = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "runs": [72, 41, np.nan, 33, 27],
    "balls": [45, 32, 21, np.nan, 18],
    "dismissal": ["c Carey", "b Zampa", "lbw Starc", "not out", None]
})
```

```python
scorecard.loc[scorecard["player"] == "Virat", "batting_position"] = pd.NA
scorecard
```

Use `reindex` to align squads and mark absent players:
```python
full_squad = scorecard.set_index("player").reindex(["Gill", "Rohit", "Virat", "Rahul", "Hardik", "Surya"])
```

The new row for Surya appears with `NaN`, signalling selectors to supply numbers later.
