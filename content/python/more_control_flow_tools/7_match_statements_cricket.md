# `match` Statements: Reading the Field at a Glance

`match` lets Python pattern-match game situations, much like a captain quickly scanning the field before deciding the next play. (Requires Python 3.10+.)

## Basic match usage
```python
signal = ("bowler", "left-arm", "spin")
match signal:
    case ("bowler", "right-arm", kind):
        print(f"Prepare for right-arm {kind}")
    case ("bowler", "left-arm", kind):
        print(f"Face left-arm {kind}")
    case _:
        print("Unknown signal, stay alert")
```
Patterns let us pull apart the tuple and react to its shape, not just exact values. The `_` case acts as a final safety net.

## Matching dictionaries with guards
```python
call = {"type": "appeal", "reviews_left": 1}
match call:
    case {"type": "appeal", "reviews_left": reviews} if reviews > 0:
        print("Go upstairs for DRS")
    case {"type": "appeal", "reviews_left": 0}:
        print("No reviews left—move on")
```
The `case` pulls values out of a dictionary, and the `if` guard checks extra conditions before the block runs.

## Destructuring nested structures
```python
next_over_plan = {
    "bowler": "Bumrah",
    "field": ("slip", "gully", "point"),
}
match next_over_plan:
    case {"bowler": name, "field": (first, *rest)}:
        print(f"{name} with close catchers at {first} and friends {rest}")
```
We can unpack the inner tuple right inside the `case`, giving us named variables for the field placements.

## Matching with alternative patterns
```python
message = {"mode": "result", "margin": 5}
match message:
    case {"mode": "result", "margin": margin} if margin >= 10:
        print("Commanding win")
    case {"mode": "result", "margin": margin} if 1 <= margin < 10:
        print("Nail-biter win")
    case {"mode": "tie"}:
        print("Match tied—prepare for super over")
```
Multiple guarded cases cover different winning margins, plus an alternative branch for a tied finish.

`match` statements let Python recognise complex cricket scenarios in one glance, leading to precise responses without long chains of `if` checks.
