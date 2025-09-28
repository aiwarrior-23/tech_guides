# Indexing with NA Values: Three-State Logic

Filtering with nullable booleans respects `pd.NA`.


```python
import pandas as pd

flags = pd.Series([True, False, None, True], index=["Gill", "Rohit", "Virat", "Rahul"], dtype="boolean")
```

```python
available = flags
available
```

Use `.fillna(False)` when you want to treat unknowns as not available, or drop them explicitly.
```python
squad = available.dropna()
```
