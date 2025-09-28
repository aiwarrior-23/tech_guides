# Weighted Window: Custom Emphasis Within the Window

`rolling(window, win_type=...)` applies SciPy window functions when SciPy is installed.


```python
import pandas as pd

run_rate = pd.Series(
    [6, 7, 8, 5, 9, 10, 7, 6, 11, 8],
    index=pd.Index(range(1, 11), name="over"),
    name="runs"
)
```

```python
run_rate.rolling(window=3, win_type='triang').mean()
```

For manual weights, multiply before summing:
```python
weights = pd.Series([0.2, 0.3, 0.5], index=[-2, -1, 0])
weighted = run_rate.rolling(3).apply(lambda arr: (arr * weights.values).sum(), raw=True)
```

Heavier weights on recent overs mirror coaching focus during chases.
