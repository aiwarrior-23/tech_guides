# Raising Exceptions: Sounding the Dressing-Room Alarm

Sometimes your code needs to raise its own exception—like a coach halting practice when a player signs of injury.

## Using `raise`
```python
def record_score(runs):
    if runs < 0:
        raise ValueError("Runs cannot be negative")
    return runs
```
The explicit `raise` stops the program and delivers a clear message to whoever called the function.

## Re-raising after logging
```python
try:
    process_ball(event)
except KeyError as error:
    log_error(error)
    raise
```
After logging, `raise` with no arguments rethrows the exception so higher-level code can respond.

Raising exceptions ensures bad data or impossible scenarios do not slip quietly into the match report.
