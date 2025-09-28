# Getting and Setting Options

```python
import pandas as pd

pd.get_option('display.max_rows')
pd.set_option('display.max_rows', 20)
```

Reset to defaults when sharing notebooks:
```python
pd.reset_option('display.max_rows')
```
