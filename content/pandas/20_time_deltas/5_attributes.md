# Timedelta Attributes

Access components using `.dt` properties.


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

```python
durations.dt.components
```

This breaks each timedelta into days, hours, minutes, seconds—great for tracking long Test sessions.
