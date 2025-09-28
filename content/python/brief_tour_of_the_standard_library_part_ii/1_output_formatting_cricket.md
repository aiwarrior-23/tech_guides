# Output Formatting: Publishing Polished Reports

Advanced modules help polish data for release—think of them as the design team turning raw stats into glossy infographics.

## `pprint` for clean structures
```python
from pprint import pprint

player_stats = {"Gill": {"runs": 94, "balls": 72}, "Rahul": {"runs": 58, "balls": 45}}
pprint(player_stats)
```
`pprint` lays out nested dictionaries neatly, ideal for quick reviews.

## `textwrap` for commentary snippets
```python
import textwrap

wrap = textwrap.fill(long_commentary, width=50)
print(wrap)
```
`textwrap` keeps bulletins readable on narrow screens.

Formatted output ensures your cricket insights look as professional as they read.
