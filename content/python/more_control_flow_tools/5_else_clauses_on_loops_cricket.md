# `else` Clauses on Loops: Victory Lap After the Over

Loop `else` blocks run when the loop finishes naturally—no `break`, no sudden rain. It is the team's chance to celebrate a clean over.

## Searching for a wicket
```python
balls = ["dot", "single", "single", "dot"]
for ball in balls:
    if ball == "W":
        print("Wicket taken! Change of plans.")
        break
else:
    print("No wickets conceded—solid over.")
```
Because we never hit `break`, the `else` part fires, praising the bowler for keeping things calm.

## Spotting a boundary
```python
balls = [1, 0, 2, 1, 1, 2]
for ball in balls:
    if ball >= 4:
        print("Boundary alert! Tighten the field.")
        break
else:
    print("No boundaries—pressure stays on the batters.")
```
The `else` acts as a tidy summary when no big shots sneak through.

## `else` on `while` loops
```python
runs_needed = 6
balls_left = 3
while balls_left > 0:
    if runs_needed <= 0:
        print("Chase complete, stop here!")
        break
    runs_needed -= 2
    balls_left -= 1
else:
    print("Innings closed—runs still needed.")
```
When the `while` loop exits because the condition turned false (not because of a `break`), the `else` clause gives a final verdict.

Loop `else` statements are the post-over summary: they run when everything played out smoothly.
