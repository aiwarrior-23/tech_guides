# Previous Behaviour: Views That Tripped Up Analysts

Before Copy-on-Write, slicing often returned a *view*: two objects sharing the same underlying memory. Editing the slice could silently modify the original innings sheet.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

```python
subset = innings[innings["runs"] > 30]
subset["strike_rate"] = subset["runs"] / subset["balls"] * 100
```

Without CoW, this sometimes edited `innings` too, triggering the infamous `SettingWithCopyWarning` or—worse—mutating the original without warning. Analysts learned to call `.copy()` defensively.
