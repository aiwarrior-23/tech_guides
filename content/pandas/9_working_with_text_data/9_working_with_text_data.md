# Working with Text Data: Cleaning Commentary Feeds for Analysis

Live commentary strings hold valuable clues—shot type, bowler, dismissal info. pandas string methods (`.str`) clean and analyse them without leaving Python.


```python
import pandas as pd

commentary = pd.Series([
    "1.1 Starc to Rohit, FOUR through covers",
    "1.2 Starc to Rohit, dot ball",
    "1.3 Starc to Rohit, SIX over square leg",
    "2.1 Hazlewood to Gill, single",
    "2.2 Hazlewood to Gill, OUT! edged to slip",
], name="ball")
```

