# Time Deltas: Measuring Durations Between Events

Timedeltas capture differences between timestamps—use them to compute over durations, travel times between venues, or rain delays.


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

