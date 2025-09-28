# Syntax Errors: No-Ball Whistles from the Umpire

A syntax error is Python’s way of blowing the whistle before the ball is even bowled. The code is malformed, so execution never starts.

## Spotting a missing colon
```python
if score > target
    print("Chase complete")
```
Python flags the missing colon, similar to how an umpire calls a no-ball when the bowler oversteps—play stops immediately.

## Reading the error message
```
  File "innings.py", line 1
    if score > target
                 ^
SyntaxError: expected ':'
```
The caret points to the problem spot. Fix it, and the innings can begin.

Catching syntax errors early keeps the scoreboard moving without embarrassing stoppages.
