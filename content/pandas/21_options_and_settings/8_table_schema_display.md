# Table Schema Display

Preview DataFrame schema quickly:
```python
from pandas.io.formats.printing import pprint_thing
pprint_thing(batting.info(memory_usage='deep'))
```

In pandas 1.5+, `DataFrame.info(show_counts=True)` shows non-null counts—essential for verifying data completeness before sharing stats.
