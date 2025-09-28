# Text Data Types: Series vs `StringDtype`

Pandas supports plain `object` columns and the dedicated `StringDtype` (nullable). Convert commentary to the new type for consistent behaviour.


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
commentary.astype("string")
```

`StringDtype` works well with missing values (`<NA>`) and gives access to the entire `.str` API without surprises.
