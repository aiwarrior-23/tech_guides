# Finer Control via Slicing

Target specific rows/columns before styling.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "runs": [72, 41, 18, 33, 27],
    "balls": [45, 32, 21, 28, 18],
    "strike_rate": [160.0, 128.1, 85.7, 117.8, 150.0]
})
```

```python
styler = (batting.style
          .highlight_max(subset=pd.IndexSlice[:, ['runs']], color='#d4f7d0')
          .highlight_min(subset=pd.IndexSlice[2:4, ['balls']], color='#ffd7d7'))
```
