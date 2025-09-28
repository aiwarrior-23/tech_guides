# Attribute Access: Shortcuts for Familiar Columns

Simple column names become attributes—like calling for a player by nickname. Use this for rapid exploration, but fall back to bracket syntax when names clash with methods.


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

```python
innings.runs.max()      # highest score
innings.balls.mean()    # average balls faced
```

If a column shares a name with a DataFrame method (for example `count`), attribute access fails. Clean up column names (lowercase, underscores) to make the shortcut available.

Remember: attribute access requires valid Python identifiers—no spaces or leading digits. Use `rename` to tidy raw feeds before relying on this convenience.
