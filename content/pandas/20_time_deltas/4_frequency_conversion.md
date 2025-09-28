# Frequency Conversion

Convert timedeltas to specific units via division or `dt` accessors.


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

```python
durations.dt.total_seconds() / 60  # minutes per over
```

Use `.astype('timedelta64[m]')` for vectorised conversions.
