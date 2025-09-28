# String Methods Overview: `.str` as Your Data Cleaner

`.str` turns string operations into vectorised tricks.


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

```python
commentary.str.lower()
commentary.str.contains("six", case=False)
```

Chain methods to normalise whitespace, remove punctuation, or expand abbreviations.
```
commentary.str.replace('OUT!', 'wicket', regex=False)
```
