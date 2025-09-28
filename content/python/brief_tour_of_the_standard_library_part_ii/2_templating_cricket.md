# Templating: Reusable Match-Day Scripts

Python’s templating tools let you craft reusable message formats—handy when sending daily team updates or social posts.

## `string.Template`
```python
from string import Template

message = Template("$team defeat $opponent by $margin runs")
print(message.substitute(team="India", opponent="Australia", margin=24))
```
Templates use concise placeholders ideal for analysts who prefer lightweight syntax.

## Why templating matters
- Keeps recurring announcements consistent.
- Allows non-coders to edit templates safely.
- Works well with translation or localisation workflows.

Templating reduces manual effort while maintaining a unified voice across channels.
