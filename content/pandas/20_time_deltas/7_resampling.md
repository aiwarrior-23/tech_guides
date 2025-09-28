# Resampling Timedelta Data

Resample by duration buckets with `.resample` once you have a TimedeltaIndex.

```python
import pandas as pd

cum_time = pd.to_timedelta(['0:00:00', '0:10:00', '0:20:00', '0:30:00'])
rr = pd.Series([8, 7, 9, 6], index=cum_time)
rr.resample('10T').mean()
```

Use `'10T'` (ten minutes) or `'6min'` depending on your preferred notation.
