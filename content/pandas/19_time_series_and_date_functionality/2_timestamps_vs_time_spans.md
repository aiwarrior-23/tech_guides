# Timestamps vs Time Spans

- **Timestamps**: specific instants (`2024-03-24 19:32`).
- **Time spans**: durations (`6 overs`, `2 days`).


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

```python
timestamps = ball_times.index
```

Use `pd.Timestamp` for precise moments and `pd.Timedelta` for durations.
