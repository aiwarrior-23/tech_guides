# Values Considered “Missing”: Know What pandas Flags

pandas treats `np.nan`, `None`, `NaT`, and some string tokens as missing values.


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
scorecard.isna()
```

Custom placeholders (e.g., "DNB", "-", "NA") appear in real score feeds. Convert them explicitly:
```python
raw = pd.Series(["41", "DNB", "-"])
raw.replace(["DNB", "-"], pd.NA).astype("Int64")
```
