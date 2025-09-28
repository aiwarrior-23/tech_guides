# Construction: Creating Nullable Integer Series

Convert floats with missing values into `Int64` without losing information.


```python
import pandas as pd
import numpy as np

overs = pd.Series([6, 4, np.nan, 10], name="overs_bowled")
```

```python
overs.astype("Int64")
```

Build directly from Python lists using `pd.Series(..., dtype="Int64")` to safeguard jersey numbers that occasionally go missing in the feed.
