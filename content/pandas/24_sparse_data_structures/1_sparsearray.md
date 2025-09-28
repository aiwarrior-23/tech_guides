# `SparseArray`

Create a sparse array from a dense Series.

```python
import pandas as pd
runs = pd.Series([0, 0, 4, 0, 6, 0, 0])
sparse_runs = pd.arrays.SparseArray(runs)
sparse_runs
```

`sparse_runs.sp_values` stores non-zero entries; `.sp_index` stores their positions.
