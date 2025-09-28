# Operations: Arithmetic with Nullable Integers

Arithmetic behaves like standard integers while preserving nulls.


```python
import pandas as pd
import numpy as np

overs = pd.Series([6, 4, np.nan, 10], name="overs_bowled")
```

```python
overs_int = overs.astype("Int64")
wickets = pd.Series([2, 1, 0, 3], dtype="Int64")
strike_rate = (overs_int * 6) / wickets
strike_rate
```

Division yields floats, but missing inputs stay `NaN`. Use `.fillna()` before exporting summaries.
