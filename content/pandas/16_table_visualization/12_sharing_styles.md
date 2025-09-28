# Sharing Styles Across Analysts

Package styling into helper functions stored in a shared utilities module.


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
def team_style(df):
    return (df.style
            .format({'strike_rate': '{:.1f}'})
            .background_gradient(subset=['runs'], cmap='Greens')
            .set_caption('Mumbai Indians – Batting Card'))

styled = team_style(batting)
```
