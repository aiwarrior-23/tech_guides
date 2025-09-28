# Expanding Window: Cumulative Averages

Track season-long strike rate as every innings completes.


```python
import pandas as pd

run_rate = pd.Series(
    [6, 7, 8, 5, 9, 10, 7, 6, 11, 8],
    index=pd.Index(range(1, 11), name="over"),
    name="runs"
)
```

```python
run_rate.expanding(min_periods=1).mean()
```

Combine with `.agg` to produce cumulative totals alongside averages:
```python
run_rate.expanding().agg(['sum', 'mean'])
```

Use this for cumulative economy rates in long spells.
