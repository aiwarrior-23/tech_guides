# Exponentially Weighted Window: Fast Adapting Metrics

Exponentially weighted functions respond to recent changes while never fully discarding history.


```python
import pandas as pd

run_rate = pd.Series(
    [6, 7, 8, 5, 9, 10, 7, 6, 11, 8],
    index=pd.Index(range(1, 11), name="over"),
    name="runs"
)
```

```python
run_rate.ewm(span=3, adjust=False).mean()
```

Parameters:
- `span`, `halflife`, or `alpha` control decay.
- `adjust=False` uses recursive form, aligning with many sports analytics formulas.

Ideal for generating commentary lines like “Run rate trend (EWMA span=3) has climbed to 8.4”.
