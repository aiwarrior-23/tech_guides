# Table Visualisation: Styling Scorecards for Presentations

Pandas `Styler` objects turn DataFrames into formatted HTML tables—perfect for media briefings, internal dashboards, or quick exports to Excel/LaTeX.


```python
import pandas as pd

batting = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "runs": [72, 41, 18, 33, 27],
    "balls": [45, 32, 21, 28, 18],
    "strike_rate": [160.0, 128.1, 85.7, 117.8, 150.0]
})
```

