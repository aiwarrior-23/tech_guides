# Indexing and Selecting Data: Calling the Right Shot from the Pavilion

Scouting reports are useless if you cannot pull exact rows, overs, or player records on demand. This chapter turns pandas indexing into second nature so you grab Gill's dot-ball percentage or Rahul's death-overs strike rate before the third umpire has finished checking the replay.

We will work with a single `DataFrame` named `innings`, representing a six-batter scorecard. Each section extends familiar cricket scenarios—selecting by player name, slicing overs, sampling random deliveries—so analysts and coaches speak the same language.

Feel free to copy the setup snippet into your notebook before experimenting:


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

