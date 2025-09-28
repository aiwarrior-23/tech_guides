# Windowing Operations: Momentum Metrics Over Time

Rolling, expanding, and exponentially weighted windows highlight trends in run rates, partnerships, or bowling spells. Use them to smooth ball-by-ball noise and provide actionable insights mid-innings.


```python
import pandas as pd

run_rate = pd.Series(
    [6, 7, 8, 5, 9, 10, 7, 6, 11, 8],
    index=pd.Index(range(1, 11), name="over"),
    name="runs"
)
```

