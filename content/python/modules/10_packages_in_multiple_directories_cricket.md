# Packages in Multiple Directories: Franchise Camps Across Cities

Large organisations sometimes split a package across several folders—like a cricket franchise running academies in Mumbai, Bengaluru, and Dubai under the same banner. Python namespace packages make this possible.

## Creating namespace packages
```
academy_core/
    training/
        __init__.py  # left empty or omitted for namespace packages
        fitness.py
academy_regional/
    training/
        spin_lab.py
```
Place both directories on `sys.path` (or install them). Python merges their `training` subpackages into a single namespace.

## Importing from the combined package
```python
import training.fitness
import training.spin_lab
```
Both modules load even though they live in different locations. Each camp contributes its own drills while sharing the same brand.

## Using `pkgutil.extend_path`
```python
# training/__init__.py
from pkgutil import extend_path
__path__ = extend_path(__path__, __name__)
```
This helper expands the package path at runtime, ensuring any extra directories marked for `training` get folded into the namespace.

Namespace packages keep sprawling cricket programs organised, letting satellite academies plug into the same import path without stepping on each other.
