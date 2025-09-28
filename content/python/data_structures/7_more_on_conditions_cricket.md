# More on Conditions: Calling the Shots

Conditions in Python are the decision calls a captain makes on the field. They help us react to scores, wickets, and match situations on the fly.

## Basic `if-elif-else`
```python
runs_needed = 12
balls_left = 6
if runs_needed > balls_left * 2:
    print("Ask the big hitter to swing for the stands")
elif runs_needed > balls_left:
    print("Rotate strike and find gaps")
else:
    print("Calm chase, just keep ticking")
```
We compare runs needed with balls available to decide the mood in the middle.

## Checking multiple conditions together
```python
is_set_batter = True
is_spinner_bowling = False
if is_set_batter and not is_spinner_bowling:
    print("Take on the medium pacer")
```
Logical words like `and`, `or`, and `not` let us craft simple cricket logic.

## Using expressions inside conditions
```python
scoreboard = {"Gill": 45, "Kishan": 18}
if (current := scoreboard.get("Gill", 0)) >= 50:
    print("Gill brings up a fifty!")
else:
    print(f"Gill needs {50 - current} more for his fifty")
```
The walrus operator `:=` stores the fetched score while we test it, so we do not look it up twice.

## Ternary expressions for quick notes
```python
extras = 12
note = "Tidy bowling" if extras < 10 else "Cut down the wides"
print(note)
```
Short, punchy choices help us add side-comments without setting up a full `if` block.

Conditions make Python react like a sharp cricket brain, ready to change plans as the chase twists and turns.
