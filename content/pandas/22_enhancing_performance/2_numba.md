# Numba: JIT for Custom Aggregations

Decorate Python functions with `@numba.njit` and use them inside pandas workflows when you need compiled speed.

```python
import numba as nb
import numpy as np
import pandas as pd

balls = pd.Series([0, 4, 1, 0, 6, 0, 2, 0, 0, 4])

@nb.njit
def power_percentage(values):
    fours_or_sixes = 0
    for v in values:
        if v >= 4:
            fours_or_sixes += 1
    return fours_or_sixes / values.shape[0]

balls.rolling(6).apply(power_percentage, raw=True, engine="numba")
```

Numba shines when custom Python loops operate on millions of rows. Remember to install `numba` and pass `engine="numba"` (with optional `engine_kwargs={"parallel": True}`) to exploit parallel threads.
