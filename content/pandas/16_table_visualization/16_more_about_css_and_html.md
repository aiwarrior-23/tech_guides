# Advanced CSS / HTML Customisation

Inject custom CSS selectors for branding.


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
          .set_table_styles([
              {'selector': 'thead th', 'props': [('background-color', '#1f2933'), ('color', 'white')]},
              {'selector': 'tbody tr:nth-child(even)', 'props': [('background-color', '#f1f5f9')]},
          ]))
```

Embed the resulting HTML in Jinja2 templates for full control over layout.
