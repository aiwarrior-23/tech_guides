# Duplicate Labels: Avoiding Mix-Ups When Names Repeat

When two rows share the same index label, selections may return multiple results or overwrite data unexpectedly. This section tackles detection, consequences, and prevention.


```python
import pandas as pd

scores = pd.DataFrame({
    "player": ["Gill", "Gill", "Rahul"],
    "runs": [72, 10, 33],
    "balls": [45, 6, 28]
}).set_index("player")
```

