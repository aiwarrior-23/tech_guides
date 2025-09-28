# Setting Classes / Linking External CSS

Assign CSS classes when embedding tables into a broader web layout.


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
          .set_table_attributes('class="scorecard"')
          .format({'strike_rate': '{:.1f}'}))
```

Link to a stylesheet that defines `.scorecard { ... }` for consistent branding.
