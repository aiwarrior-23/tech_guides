# MultiIndex and Advanced Indexing: Capturing Every Ball in Context

Cricket feeds arrive with natural hierarchies—phase → over → ball, venue → innings → batter. pandas MultiIndex mirrors that structure so you can drill down without losing context. Use the snippets below to master creation, slicing, sorting, and specialised lookups.

Feel free to lift the sample setup for practice:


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

