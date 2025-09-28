# Formatting the Display

Use `.format` or `.format_index` to control number formats and text.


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
          .format({'runs': '{:.0f}', 'strike_rate': '{:.1f}'})
          .format_index(str.upper))
styler
```

`format` accepts functions as well, letting you insert emojis or abbreviations if the social team insists.
