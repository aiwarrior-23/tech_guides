# Time Series and Date Functionality: Scheduling and Momentum Analysis

From over-by-over timelines to multi-day Tests, pandas time-series tools keep your data aligned with the clock. These notes cover timestamps, ranges, resampling, offsets, and timezone handling for cricket analytics.


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

