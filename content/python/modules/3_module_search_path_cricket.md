# The Module Search Path: Where the Team Looks for Playbooks

When Python sees `import`, it scans a list of folders—`sys.path`—for the requested module. Imagine the squad rummaging through travel trunks, looking for the right training manual.

## Inspecting `sys.path`
```python
import sys

for location in sys.path:
    print(location)
```
These directories include the current project, installed site-packages, and any custom paths you add. If the code runs on the analyst's laptop or on a stadium server, the list will adjust accordingly.

## Adding a practice folder on the fly
```python
import sys
sys.path.append("/home/coach/cricket_lab")

import spin_tricks
```
Appending to `sys.path` is like telling the team, "Check the practice shed as well—there's a new spin-bowling guide in there." This change lasts for the current run, so use it sparingly.

## PYTHONPATH environment variable
```bash
PYTHONPATH=/home/coach/cricket_lab python match_review.py
```
Setting `PYTHONPATH` before launching Python prepends custom locations to the search path, ensuring the analysis script can locate every bespoke module.

Understanding the search path prevents those frantic moments before a match when a crucial module goes missing.
