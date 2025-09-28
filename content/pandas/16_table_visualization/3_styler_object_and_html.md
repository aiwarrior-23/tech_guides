# Styler and HTML Output

Render to HTML for websites or newsletters.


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
html_table = (batting.style
              .format({'strike_rate': '{:.1f}'})
              .set_caption('India vs Australia – Batting Summary')
              .to_html())

with open('exports/batting_summary.html', 'w', encoding='utf-8') as f:
    f.write(html_table)
```
