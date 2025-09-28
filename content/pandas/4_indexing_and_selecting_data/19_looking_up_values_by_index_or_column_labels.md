# Looking Up Values by Index/Column Labels: Instant Answers

Quick lookups feed commentators the numbers they crave mid-over.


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
# Gill’s boundary tally
innings.loc["Gill", "fours"]

# Rahul’s runs via Series lookup
innings["runs"].at["Rahul"]
```

For multi-level indexes (topic 3.4), combine `.xs` with tuples to pull precise records.
```python
multi = innings.set_index(["batting_pos", innings.index])
multi.xs((5, "Rahul"))
```
