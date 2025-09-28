# The `dir()` Function: Inventorying the Dressing Room

`dir()` shows the attributes available on a module or object, just like laying every piece of gear on the dressing-room table before a match.

## Inspecting a module
```python
import scoring_tools

print(dir(scoring_tools))
```
The output lists functions, constants, and helper objects packed inside `scoring_tools`, revealing the playbook at a glance.

## Checking a single object
```python
match_summary = {
    "venue": "Delhi",
    "result": "won",
}
print(dir(match_summary))
```
Calling `dir()` on a dictionary lists its built-in methods such as `keys`, `values`, and `items`—handy when you forget the exact name mid-crunch.

## Filtering for signal over noise
```python
gear = dir(scoring_tools)
usable = [name for name in gear if not name.startswith("__")]
print(usable)
```
Special names beginning with `__` are Python’s internal tools. Filtering them out gives a cleaner list of everyday functions we intend to use.

With `dir()`, each module feels less mysterious—you immediately know what tactics and utilities a teammate has packed inside.
