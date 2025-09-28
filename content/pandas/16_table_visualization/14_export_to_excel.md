# Export to Excel with Styling

`Styler.to_excel` retains formatting in Excel files (pandas ≥1.4).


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
styler.to_excel('exports/batting_card.xlsx', engine='openpyxl')
```
