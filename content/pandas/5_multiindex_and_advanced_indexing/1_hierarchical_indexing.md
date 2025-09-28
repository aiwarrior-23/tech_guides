# Hierarchical Indexing: Building the Match Pyramid

MultiIndex lets you attach multiple labels to each row—perfect for representing phase, over, and ball together.


```python
import pandas as pd

balls = pd.DataFrame({
    "runs_off_bat": [0, 1, 4, 0, 6, 2, 1, 0, 4, 1, 0, 2],
    "extras": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0],
    "bowler": [
        "Starc", "Starc", "Starc", "Starc", "Starc", "Starc",
        "Hazlewood", "Hazlewood", "Hazlewood", "Hazlewood", "Hazlewood", "Hazlewood"
    ],
    "batter": [
        "Rohit", "Rohit", "Rohit", "Rohit", "Rohit", "Rohit",
        "Gill", "Gill", "Gill", "Gill", "Gill", "Gill"
    ]
})
balls.index = pd.MultiIndex.from_product(
    [["Powerplay 1"], [1, 2], [1, 2, 3, 4, 5, 6]],
    names=["phase", "over", "ball"]
)
```

```python
balls.head()
```

Each row now carries three levels in its index. Access all balls from over 2 with:
```python
balls.loc[("Powerplay 1", 2)]
```

You can also stack batting cards:
```python
batting = innings.copy()
batting["match"] = "IND v AUS"
batting = batting.set_index(["match", batting.index])
```
Now `batting.index.names` returns `['match', 'player']`, giving every selection an explicit match reference.
