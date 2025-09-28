# Operations on Timedeltas

Add/subtract to shift schedules or compute break times.


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

```python
split_times = durations + pd.to_timedelta('0:02:00')
split_times
```

Subtract to see delays:
```python
rain_delay = pd.to_timedelta('0:30:00')
resume_time = pd.Timestamp('2024-03-24 20:00') + rain_delay
```
