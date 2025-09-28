# Exceptions: Match Interruptions Mid-Over

Exceptions signal that something unexpected happened while the code was running—like sudden rain halting play after the ball is released.

## Example: division by zero
```python
run_rate = total_runs / overs  # overs might be zero during setup
```
If `overs` equals zero, Python raises a `ZeroDivisionError`, and execution stops unless we handle it.

## Understanding the traceback
```
ZeroDivisionError: division by zero
```
The traceback explains which line triggered the interruption, helping us adjust tactics.

Exceptions are a built-in safety net, ensuring the match pauses before chaos spreads through the scoreboard.
