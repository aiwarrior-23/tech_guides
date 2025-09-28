# Importing `*` From a Package: Opening Every Kit Bag at Once

Using `from package import *` dumps every public name into the current namespace—like tipping all the gear from multiple kit bags onto the floor. Occasionally useful, often messy.

## How it works
```python
from franchise.batting import *

cover_drive()
```
`__all__` inside `franchise/batting/__init__.py` controls which names get imported. Without `__all__`, Python grabs everything that does not start with an underscore.

## Why to be cautious
- Name clashes become likely (`coach` from batting might overwrite `coach` from bowling).
- Readers cannot tell where a function originated.
- Static analysis tools struggle to follow the code.

## Prefer explicit imports
```python
from franchise.batting import cover_drive, pull_shot
```
Importing only what you need keeps the dressing room organised and makes the playbook easy to follow.

Reserve star imports for quick interactive sessions or to expose a curated API defined in `__all__`.
