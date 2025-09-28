# Tooltips and Captions

Add context directly inside the table.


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
          .set_caption('Key batting metrics vs AUS')
          .set_table_styles({
              'caption': {
                  'selector': 'caption',
                  'props': [('font-size', '14px'), ('font-weight', 'bold')]
              }
          }))

notes = pd.DataFrame({'strike_rate': ['SR > 150 is elite', '', '', '', '']})
styler = styler.set_tooltips(notes)
```
