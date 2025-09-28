# Boolean Indexing: Highlighting Specialists for Strategy Huddles

Boolean masks filter players the way a head coach filters clips—“show me everyone who cleared the ropes”.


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
# Batters with at least one six
innings[innings["sixes"] > 0]

# Finisher candidates
df = innings.copy()
df["strike_rate"] = df["runs"] / df["balls"] * 100
mask = (df["strike_rate"] >= 140) & (df["batting_pos"] >= 5)
df[mask]
```
Combine masks with `&` (AND), `|` (OR), and `~` (NOT). Always wrap each comparison in parentheses.
