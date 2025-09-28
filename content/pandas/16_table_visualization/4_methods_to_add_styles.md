# Methods to Add Styles

Common styling helpers include:
- `highlight_max/min`
- `background_gradient`
- `apply` / `applymap`
- `set_table_styles`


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
          .background_gradient(subset=('runs',), cmap='Greens')
          .highlight_min(subset=('strike_rate',), color='#ffcccc'))
```
