# Table Styles

Use `set_table_styles` for layout adjustments like header backgrounds or borders.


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
styler = batting.style.set_table_styles([
    {'selector': 'th', 'props': [('background-color', '#0f172a'), ('color', 'white')]},
    {'selector': 'td', 'props': [('padding', '0.5rem')]}
])
```

Combine with `.set_properties` to apply CSS to specific columns or rows.
