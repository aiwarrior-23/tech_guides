# Styler Object & Customising Display

Create a `Styler` from any DataFrame and apply formatting chains.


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
styler = batting.style.format({'strike_rate': '{:.1f}'})
styler.highlight_max(subset=['runs'], color='#d4f7d0')
```

The Styler holds HTML/CSS instructions until you render or export it.
