# Parsing Timedeltas

Use `pd.to_timedelta` to convert strings or numbers into timedeltas.


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

```python
durations
```

Supports formats like `'90s'`, `'5m30s'`, or `'00:25:05'` (HH:MM:SS).
