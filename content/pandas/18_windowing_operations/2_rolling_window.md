# Rolling Window: Moving Average Run Rate

Smooth run rate over the last 3 overs to gauge momentum.


```python
import pandas as pd

run_rate = pd.Series(
    [6, 7, 8, 5, 9, 10, 7, 6, 11, 8],
    index=pd.Index(range(1, 11), name="over"),
    name="runs"
)
```

```python
run_rate.rolling(window=3, min_periods=1).mean()
```

Add additional statistics:
```python
run_rate.rolling(3).agg(['mean', 'sum', 'max']).head()
```

Set `center=True` to align the window with the middle over for presentation on broadcast graphics.
