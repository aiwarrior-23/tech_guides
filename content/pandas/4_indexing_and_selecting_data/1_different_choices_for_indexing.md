# Different Choices for Indexing: Picking the Right Lens

pandas offers several entry points into your scorebook. Choosing the right one keeps selections intuitive and avoids accidental drop catches in your data pipeline.


```python
import pandas as pd

innings = pd.DataFrame({
    "runs": [72, 41, 18, 0, 33, 27],
    "balls": [45, 32, 21, 5, 28, 18],
    "fours": [8, 5, 2, 0, 3, 2],
    "sixes": [2, 2, 0, 0, 1, 1],
    "dismissal": [
        "c Carey b Zampa",
        "b Zampa",
        "lbw Starc",
        "run out",
        "not out",
        "b Hazlewood"
    ],
    "batting_pos": [1, 1, 3, 4, 5, 6]
}, index=["Gill", "Rohit", "Virat", "Iyer", "Rahul", "Hardik"])
```

### Column-style brackets
Use square brackets when you want quick columns by label—exactly how you pull `runs` or `balls` for a commentary note.

```python
innings["runs"]               # Series with runs per batter
innings[["runs", "balls"]]    # mini scorecard for quick reference
```

### `.loc` for labels
`loc` is like calling out the batter’s name and the statistic you need.

```python
innings.loc["Gill", "runs"]
innings.loc[["Gill", "Rahul"], ["runs", "dismissal"]]
```

### `.iloc` for positions
When coaches talk about “top three” or “finishers”, they’re thinking in positions. Use integer offsets.

```python
innings.iloc[:3, :2]
innings.iloc[-2:]
```

### Attribute access
Simple column names become attributes—handy for quick peeks.

```python
innings.runs.mean()
```

### `.at` / `.iat` for scalars
Grab a single cell faster than a direct boundary.

```python
innings.at["Gill", "runs"]
innings.iat[0, 0]
```

Knowing each tool’s sweet spot keeps your analysis crisp—just like choosing the right bat for the pitch.
