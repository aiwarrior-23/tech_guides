# Splitting and Replacing: Isolating Bowlers, Batters, Outcomes

Break commentary into structured fields with `str.split` and `str.replace`.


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
parts = commentary.str.split(',', expand=True)
parts.columns = ["delivery", "description", "result"]
parts.head()
```

Clean up shot descriptions:
```python
parts["result"] = parts["result"].str.strip().str.replace('dot ball', 'dot', regex=False)
```

Use `str.replace` with regex to standardise multiple variants (`"single"`, `"1 run"`, etc.).
