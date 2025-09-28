# Copy-on-Write: Keeping Scorecards Accurate Without Surprise Mutations

Pandas 2.0 introduced Copy-on-Write (CoW) so that slicing a DataFrame no longer keeps a hidden link to the original. Analysts can pass around subsets of a scorecard without worrying that edits will leak back unexpectedly.

Throughout these notes, we work with a simple batting card and show how CoW changes everyday workflows.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

