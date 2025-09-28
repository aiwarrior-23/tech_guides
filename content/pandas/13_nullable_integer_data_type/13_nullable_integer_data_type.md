# Nullable Integer Data Type: Keeping Overs and Wickets Accurate

Traditional NumPy integers can’t represent `NaN`, so analysts resorted to floats and lost precision. pandas’ nullable `Int64` dtype solves this by supporting missing values alongside integers—ideal for overs, wickets, or jersey numbers.


```python
import pandas as pd
import numpy as np

overs = pd.Series([6, 4, np.nan, 10], name="overs_bowled")
```

