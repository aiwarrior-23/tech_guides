# Working with Missing Data: Handling Rain Delays and Patchy Feeds

Cricket datasets inherit gaps—DLS adjustments, missing dismissal info, or sensors losing signal mid-ball. pandas offers tools to identify, summarise, and patch these holes so your analysis stays honest.


```python
import pandas as pd
import numpy as np

scorecard = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "runs": [72, 41, np.nan, 33, 27],
    "balls": [45, 32, 21, np.nan, 18],
    "dismissal": ["c Carey", "b Zampa", "lbw Starc", "not out", None]
})
```

