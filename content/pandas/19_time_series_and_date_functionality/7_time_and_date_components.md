# Time & Date Components

Access components for filtering or feature creation.


```python
import pandas as pd

ball_times = pd.Series(
    [6, 4, 1, 0, 6, 2],
    index=pd.date_range('2024-03-24 19:30', periods=6, freq='2min'),
    name='runs'
)
```

```python
ball_times.index.hour
ball_times.index.minute
ball_times.index.day_name()
```

Add them back to the DataFrame for grouped analysis (e.g., scoring tempo per session).
