# “Compiled” Python Files: Keeping the Playbook Warmed Up

After importing a module, Python stores a compiled version (`.pyc`) inside the `__pycache__` directory. Think of `.pyc` files as pre-warmed playbooks—ready for faster access the next time the team meets.

## Seeing the cache appear
```python
import fielding_drills
```
Running an import like this creates `__pycache__/fielding_drills.cpython-311.pyc` (the exact name depends on the Python version). The compiled bytecode helps future imports load without re-parsing the original script.

## Cache updates when the plan changes
If you edit `fielding_drills.py`, Python notices the timestamp and regenerates the `.pyc` file automatically, so outdated tactics never linger.

## Safe to delete
When storage gets messy, deleting the `__pycache__` folder is harmless. Python rebuilds it the next time you import the module, just as coaches refresh their notes before each series.

Compiled files are simply performance helpers—no need to manage them manually, but handy to know when explaining that mysterious `__pycache__` folder to a teammate.
