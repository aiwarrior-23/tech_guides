# Intra-package References: Calling a Teammate in the Same Academy

Modules inside a package often need to talk to each other. Relative imports behave like intercoms within the same training complex.

## Using relative imports
```python
# franchise/bowling/yorkers.py
from .grip import seam_position
from ..batting.feedback import review_shot
```
- `.` refers to the current package level (`bowling`).
- `..` jumps up one level to the parent (`franchise`).

## Why relative imports help
- Renaming the top-level package (`franchise` to `academy`) does not break internal links.
- The intent is clear: we are reaching sideways or upward within the same academy.

## Mixing with absolute imports
```python
from franchise.analytics import wagon_wheel
```
Absolute imports still shine when referencing public modules meant for wider use. Use them alongside relatives when clarity matters.

Relative imports keep communication lines tidy within the package, so coaches collaborate without guessing full paths.
