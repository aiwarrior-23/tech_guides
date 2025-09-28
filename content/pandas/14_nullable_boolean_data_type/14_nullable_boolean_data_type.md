# Nullable Boolean Data Type: Handling Unknown Conditions Gracefully

The `boolean` dtype stores `True`, `False`, and `pd.NA` in one column, avoiding awkward float conversions (`1.0`, `0.0`). Use it for flags like availability, power-play intent, or DRS success when information might be missing.


```python
import pandas as pd

flags = pd.Series([True, False, None, True], index=["Gill", "Rohit", "Virat", "Rahul"], dtype="boolean")
```

