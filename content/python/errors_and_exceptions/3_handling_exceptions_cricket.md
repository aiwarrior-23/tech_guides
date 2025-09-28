# Handling Exceptions: Rain Covers at the Ready

Handling exceptions lets the program recover gracefully—much like grounds staff rolling out covers the moment rain starts.

## Basic try/except
```python
try:
    run_rate = total_runs / overs
except ZeroDivisionError:
    run_rate = 0
    print("Overs not set yet; using run rate 0.")
```
The `try` block attempts the risky play, and `except` catches the error, preventing a full collapse.

## Multiple except clauses
```python
try:
    shot = highlights[index]
except IndexError:
    print("No highlight for that ball")
except TypeError:
    print("Highlights list not ready")
```
Different exceptions demand different responses, just like fielding changes depend on who is on strike.

Handled properly, exceptions keep the analysis ticking despite surprise hiccups.
