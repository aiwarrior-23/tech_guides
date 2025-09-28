# Concatenation: Building Narratives from Components

Combine columns or Series to craft social-media ready snippets.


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
summary = parts["delivery"].str.strip() + " – " + parts["result"].str.strip()
summary
```

Use `Series.str.cat` for advanced joins with custom separators or filling missing pieces.
```python
parts["shot"] = parts["description"].str.split(' to ').str[-1]
parts["tweet"] = parts["delivery"].str.strip().str.cat(parts["shot"], sep=' | ')
```
