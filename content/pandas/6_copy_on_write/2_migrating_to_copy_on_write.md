# Migrating to Copy-on-Write: Adjusting Your Match Workflow

With CoW enabled, pandas creates an independent copy whenever you write through a slice. Migration tips:


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

1. **Drop redundant `.copy()` calls** after filters—CoW already isolates them.
2. **Keep `.loc` assignments** (the recommended style) since they still work identically.
3. **Audit benchmarks**: CoW may introduce a small overhead the first time you mutate a slice. Profile long pipelines before match day.

Try toggling the option to compare behaviour:
```python
pd.set_option("mode.copy_on_write", True)
```
