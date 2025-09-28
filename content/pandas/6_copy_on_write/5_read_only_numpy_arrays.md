# Read-Only NumPy Arrays: When pandas Won’t Let You Mutate In-Place

CoW marks underlying NumPy arrays as read-only until a write is necessary. You might notice this when integrating with NumPy-heavy pipelines.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

```python
arr = innings["runs"].to_numpy()
arr.flags.writeable
```

Attempting to mutate the array raises a `ValueError`. Use `.copy()` if you truly need a mutable array:
```python
arr = innings["runs"].to_numpy(copy=True)
```

This safeguard prevents accidental writes that bypass pandas’ memory manager.
