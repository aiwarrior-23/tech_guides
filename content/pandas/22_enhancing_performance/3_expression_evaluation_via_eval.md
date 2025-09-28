# Expression Evaluation via `eval()` / `query()`

`pd.eval` and `DataFrame.eval` compute expressions in compiled bytecode, reducing Python overhead.

```python
import pandas as pd

batting = pd.DataFrame({"runs": [72, 41, 18], "balls": [45, 32, 21]})
batting.eval("strike_rate = runs / balls * 100", inplace=True)
```

Use `engine='numexpr'` (default) for large numeric columns; it vectorises operations and uses multiple cores where possible. Combine with `query` for fast filtering without writing braces galore.
