# Styler Functions: `apply` and `applymap`

`apply` works row-wise or column-wise; `applymap` touches each cell.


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
def highlight_finisher(row):
    return ['background-color: #ffe08a' if row.player == 'Rahul' else '' for _ in row]

styler = batting.style.apply(highlight_finisher, axis=1)
```

Cell-level logic:
```python
styler = batting.style.applymap(lambda v: 'font-weight: bold' if isinstance(v, float) and v > 140 else '')
```
