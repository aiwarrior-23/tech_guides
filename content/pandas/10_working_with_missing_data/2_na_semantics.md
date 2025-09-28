# NA Semantics: Nullable Dtypes vs Traditional NaN

Nullable dtypes (`Int64`, `string`, `boolean`) keep missing values as `pd.NA`, enabling safe arithmetic and comparisons.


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
scorecard["runs"] = scorecard["runs"].astype("Float64")
scorecard["dismissal"] = scorecard["dismissal"].astype("string")
```

`pd.NA` propagates through operations, reminding you to decide how to fill before publishing.
