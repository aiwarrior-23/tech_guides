# Packages: Organising the Franchise Academy

Packages are folders containing modules and an `__init__.py` file. They let us split a big cricket project into themed academies—batting, bowling, analytics—while still sharing a common brand.

## A sample package layout
```
franchise/
    __init__.py
    batting/
        __init__.py
        drills.py
    bowling/
        __init__.py
        yorkers.py
```
Each subfolder with `__init__.py` becomes a package. Importing `franchise.batting.drills` loads the coaching notes for that unit without mixing them with bowling tactics.

## What goes in `__init__.py`?
```python
# franchise/__init__.py
ACADEMY = "Mumbai Juniors"
```
`__init__.py` can expose package-level constants, run setup code, or re-export key utilities so learners see a clear front door when they import the package.

Packages keep large projects tidy and let every specialist department polish its own modules without stepping on teammates’ toes.
