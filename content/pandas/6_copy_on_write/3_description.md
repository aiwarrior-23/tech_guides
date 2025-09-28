# Copy-on-Write Explained: When Copies Actually Happen

CoW delays copying data until the moment you mutate it.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

```python
subset = innings[innings["runs"] > 30]
subset["strike_rate"] = subset["runs"] / subset["balls"] * 100
```
Steps:
1. Filtering creates a view pointing to the same memory.
2. The assignment triggers a copy *only* for the rows you’re editing.
3. The original `innings` remains untouched.

Read operations stay fast. Writes become safe. That balance keeps analysts productive during live coverage.
