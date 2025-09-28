# Time Series Helpers on Series/DataFrames

Key methods:
- `.asfreq('6min')` – change frequency.
- `.shift()` – compare current over to previous.
- `.diff()` – compute run-rate changes.


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

```python
ball_times.shift(1)
ball_times.diff()
ball_times.asfreq('1min', method='ffill')
```
