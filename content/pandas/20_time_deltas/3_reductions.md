# Reductions: Total and Average Durations

Aggregate timedeltas just like numeric data.


```python
import pandas as pd

bowling_spell = pd.Series([
    '0:24:30', '0:26:10', '0:25:05', '0:27:15'
])
durations = pd.to_timedelta(bowling_spell)
```

```python
durations.sum()
durations.mean()
```

Handy for summarising bowling workloads across a series.
