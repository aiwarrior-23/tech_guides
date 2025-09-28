# Overview: Time in Cricket Data

Use time-aware indexes to:
- Align live scoring feeds with weather data.
- Resample run rates per session.
- Stitch multi-day Tests into cohesive timelines.


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

