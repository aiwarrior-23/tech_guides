# Kleene Logic: Combining Nullable Conditions

Nullable booleans follow three-valued logic (Kleene). `True & NA` yields `NA`, signalling uncertainty.


```python
import pandas as pd

flags = pd.Series([True, False, None, True], index=["Gill", "Rohit", "Virat", "Rahul"], dtype="boolean")
```

```python
fitness = pd.Series([True, pd.NA, True, False], index=flags.index, dtype="boolean")
selection = flags & fitness
selection
```

Use `.fillna(False)` or `.fillna(True)` before final decisions depending on team policy. This transparency prevents accidental inclusion of unverified players.
