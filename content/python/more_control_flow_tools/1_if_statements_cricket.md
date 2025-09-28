# If Statements: Captain's Quick Decisions

`if` statements let Python react like a cricket captain—checking the score, the pitch, or the weather before choosing a move.

## Basic run chase decisions
```python
runs_needed = 35
overs_left = 3
if runs_needed > overs_left * 6:
    print("Send the finisher, we need big swings!")
```
The condition compares runs left with maximum possible runs. If the pressure is high, we swing for the ropes.

## Adding `elif` for more scenarios
```python
if runs_needed <= overs_left * 4:
    print("Steady singles will do")
elif runs_needed <= overs_left * 5:
    print("Mix smart shots with the odd boundary")
else:
    print("Time to go aerial")
```
`elif` introduces middle ground—just like a captain weighing risk versus reward.

## Using `else` when nothing matched
```python
bowler_type = "leg-spinner"
if bowler_type == "pacers":
    print("Stand deep in the crease")
elif bowler_type == "off-spinner":
    print("Play with the turn")
else:
    print("Watch for the wrong'un")
```
`else` is the fallback when none of the earlier conditions triggered.

## Comparing multiple factors
```python
pitch = "dry"
wind_speed = 20
if pitch == "dry" and wind_speed > 15:
    print("Spinners and cutters, please")
```
Logical operators `and`, `or`, and `not` help us combine different match inputs before picking a tactic.

## Nested decisions
```python
striker_set = True
field_up = False
if striker_set:
    if field_up:
        print("Try the lofted drive")
    else:
        print("Thread the gaps")
else:
    print("Take your time and settle")
```
Placing an `if` inside another mirrors layered captaincy calls: first judge the batter’s form, then the field.

`if`, `elif`, and `else` let Python read the scoreboard and choose the right shot every single time.
