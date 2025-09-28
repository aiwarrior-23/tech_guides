# TimedeltaIndex

Set a TimedeltaIndex when the index itself represents duration (e.g., cumulative time since innings start).


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

```python
cum_time = durations.cumsum()
series = pd.Series([6, 1, 0, 4], index=cum_time)
series
```

Timedelta indexes make it easy to resample by fixed windows or align with broadcast segments.
