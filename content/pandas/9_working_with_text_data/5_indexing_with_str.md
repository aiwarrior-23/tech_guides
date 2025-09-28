# Indexing with `.str`: Selecting Commentary Matching Patterns

Filter rows directly with `.str` boolean logic.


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
sixes = commentary[commentary.str.contains('six', case=False)]
sixes
```

Target bowling spells:
```python
starc_over = commentary[commentary.str.startswith('1.')]
```

Remember to handle missing values with `na=False` when necessary.
