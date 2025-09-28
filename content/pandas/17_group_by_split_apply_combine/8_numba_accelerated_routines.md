# Numba-Accelerated Routines

For CPU-heavy work (millions of deliveries), pandas can JIT-compile custom reductions with Numba. Install `numba` and pass `engine="numba"` to GroupBy operations.

```python
import pandas as pd
import numpy as np

ball_log = pd.DataFrame({
    "over": np.repeat(range(1, 21), 6),
    "runs": np.random.randint(0, 7, size=120)
})

rolling_run_rate = (
    ball_log.groupby("over")["runs"]
            .rolling(window=3, engine="numba", engine_kwargs={"parallel": False})
            .mean()
            .reset_index(level=0, drop=True)
)
```

Why Numba helps:
- Python loops disappear; math compiles to machine code.
- Works with `.groupby().transform()` and `.rolling()` for custom metrics.
- Set `parallel=True` when calculating independent groups (e.g., per bowler) to exploit multiple cores.

Profile with `%timeit` before and after enabling Numba to ensure the overhead is worth it for your data volume.
