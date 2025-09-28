# Resampling: Grouping by Time Buckets

Summarise runs per over or per session.


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

```python
ball_times.resample('6min').sum()
```

Custom functions:
```python
ball_times.resample('6min').agg(['sum', 'mean'])
```

Use `.resample('D').sum()` to roll up multi-day matches for management reports.
