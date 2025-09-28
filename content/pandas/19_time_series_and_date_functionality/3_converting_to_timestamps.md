# Converting Strings to Timestamps

Parse match start times from score feeds.

```python
import pandas as pd

raw = pd.Series(['24-03-2024 19:30', '24-03-2024 19:32'])
parsed = pd.to_datetime(raw, format='%d-%m-%Y %H:%M')
parsed
```

Set `errors='coerce'` to flag bad values without crashing mid-innings.
