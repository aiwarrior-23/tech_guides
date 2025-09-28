# Exception Chaining: Explaining the Mix-Up

Exception chaining preserves the history of what went wrong—like a team manager explaining that a delayed bus caused the late warm-up which led to a sluggish start.

## Raising a new exception from another
```python
def load_pitch_report(path):
    try:
        with open(path, "r", encoding="utf-8") as fp:
            return fp.read()
    except FileNotFoundError as error:
        raise RuntimeError("Pitch report missing") from error
```
The `from` keyword links the new `RuntimeError` to the original cause, making the traceback more informative.

## Traceback snippet
```
RuntimeError: Pitch report missing

The above exception was the direct cause of the following exception:

FileNotFoundError: [Errno 2] No such file or directory: 'pitch.txt'
```
You see both layers: the high-level summary and the underlying issue.

Chaining keeps analysts aware of the domino effect and speeds up troubleshooting.
