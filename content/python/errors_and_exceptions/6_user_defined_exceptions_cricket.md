# User-defined Exceptions: Custom Signals for the Squad

Custom exceptions let you define cricket-specific warnings so every teammate knows exactly what went wrong.

## Creating a custom exception
```python
class PitchDampError(Exception):
    """Raised when the pitch readings show excess moisture."""

```
Inherit from `Exception` (or a suitable subclass) to make your own signal.

## Using the custom exception
```python
def check_pitch(moisture_level):
    if moisture_level > 60:
        raise PitchDampError("Need extra drying time")
```
Calling code can now respond specifically to damp-pitch issues.

## Handling it elsewhere
```python
try:
    check_pitch(72)
except PitchDampError as issue:
    schedule_super_sopper()
    print(issue)
```
Creating targeted exceptions keeps your cricket analytics pipeline expressive and easy to debug.
