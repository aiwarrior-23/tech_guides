# Chained Assignment: Still Worth Avoiding

CoW eliminates silent mutations, but chained indexing can still confuse the reader and hurt performance.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

```python
innings[innings["runs"] > 30]["runs"] = 99  # anti-pattern
```

Better:
```python
mask = innings["runs"] > 30
innings.loc[mask, "runs"] = 99
```

Even with CoW, the explicit `.loc` version communicates intent, keeps logs clearer, and avoids unnecessary copies.
