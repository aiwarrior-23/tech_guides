# Export to LaTeX

Generate LaTeX tables for printed reports.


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
latex = (batting.style
         .format({'strike_rate': '{:.1f}'})
         .to_latex(caption='Batting summary', label='tab:batting'))
```

Some styles (gradients) don’t transfer; stick to textual emphasis.
