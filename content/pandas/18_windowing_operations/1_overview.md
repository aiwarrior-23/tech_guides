# Overview: Choosing the Right Window

- **Rolling** – fixed-size window (e.g., last 3 overs).
- **Weighted** – emphasise recent balls within the window.
- **Expanding** – start at over 1, accumulate forward.
- **Exponentially Weighted** – decaying influence from older overs.


```python
import pandas as pd

run_rate = pd.Series(
    [6, 7, 8, 5, 9, 10, 7, 6, 11, 8],
    index=pd.Index(range(1, 11), name="over"),
    name="runs"
)
```

