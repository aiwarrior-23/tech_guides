# Indexing with DatetimeIndex

A DatetimeIndex enables label-based slicing by time.


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

```python
ball_times['2024-03-24 19:30':'2024-03-24 19:34']
```

Partial strings work too:
```python
ball_times['2024-03-24 19']
```

Use `.between_time('19:30', '19:40')` for daily recurring windows.
