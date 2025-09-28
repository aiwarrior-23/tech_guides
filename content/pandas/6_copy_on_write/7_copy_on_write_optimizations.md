# Optimising Pipelines with CoW Enabled

- **Batch updates**: compute new columns with `.assign()` or vectorised expressions instead of mutating row by row.
- **Reuse filtered views for reads**: reading does not copy, so chain `.loc[...]` + `.describe()` without penalty.
- **Use `eval`/`query`** for complex filters—they operate on blocks and minimise copies.
- **Profile with `%%timeit`** before and after turning on CoW to identify hotspots.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

```python
pd.set_option("mode.copy_on_write", True)
%timeit innings.assign(strike=lambda df: df["runs"] / df["balls"] * 100)
```
