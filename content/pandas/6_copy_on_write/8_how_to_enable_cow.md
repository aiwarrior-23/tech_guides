# Enabling Copy-on-Write: Match-Day Checklist

CoW is optional in pandas 2.x. Enable it near the top of your notebooks or scripts.

```python
import pandas as pd
pd.set_option("mode.copy_on_write", True)
```

To verify:
```python
pd.get_option("mode.copy_on_write")
```

Remember to set the option before you start manipulating large DataFrames; flipping it later won’t retroactively protect earlier slices.
