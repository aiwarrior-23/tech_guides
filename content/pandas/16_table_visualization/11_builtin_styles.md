# Built-in Styles

Quick start with built-ins, then customise.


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
          .hide(axis='index')
          .format({'strike_rate': '{:.1f}'})
          .background_gradient(cmap='Blues'))
```
