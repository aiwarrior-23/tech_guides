# Scalar NA Value: Using `pd.NA`

Assign `pd.NA` to nullable integer Series to indicate unknown stats.


```python
import pandas as pd
import numpy as np

overs = pd.Series([6, 4, np.nan, 10], name="overs_bowled")
```

```python
overs_int = overs.astype("Int64")
overs_int.iloc[2] = pd.NA
```

`pd.NA` propagates through calculations, reminding you to confirm data before delivering numbers to the coaching staff.
