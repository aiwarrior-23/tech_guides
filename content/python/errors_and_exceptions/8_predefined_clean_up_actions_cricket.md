# Predefined Clean-up Actions: Trusted Support Staff

Python ships with helpers that manage resources automatically—like reliable support staff who know exactly when to fold the nets.

## `contextlib.closing`
```python
from contextlib import closing
from urllib.request import urlopen

with closing(urlopen("https://cricket-data.example/api")) as response:
    feed = response.read()
```
`closing` turns objects with a `.close()` method into context managers so the connection always shuts.

## `contextlib.suppress`
```python
from contextlib import suppress

with suppress(FileNotFoundError):
    remove_old_scorecards()
```
`suppress` ignores specified exceptions, similar to staff quietly handling minor mishaps without stopping practice.

## `contextlib.ExitStack`
```python
from contextlib import ExitStack

with ExitStack() as stack:
    logs = stack.enter_context(open("logs.txt", "w"))
    nets = stack.enter_context(open("nets.txt", "w"))
    logs.write("Session logged\n")
```
`ExitStack` manages multiple resources in one place, useful when you only know at runtime how many items to open.

These standard utilities save you from writing repetitive clean-up code, keeping focus on the match insights.
