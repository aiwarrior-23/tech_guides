# The `del` Statement: Dropping Cricket Data Fast

Sometimes the scorer scribbles something wrong or a player gets subbed out. The `del` statement is the quick eraser that keeps our Python notes clean.

## Removing a single entry
```python
powerplay_runs = [4, 1, 0, 2, 6, 1]
del powerplay_runs[2]
print(powerplay_runs)
```
We deleted the third ball to fix a recording mistake. The rest of the list closes the gap automatically.

## Removing a slice
```python
commentary = [
    "Over 10: calm",
    "Over 11: wicket",
    "Rain delay",
    "Covers on",
    "Covers off",
]
del commentary[2:4]
print(commentary)
```
A rain interruption no longer matters, so we drop the middle notes in one move.

## Clearing the slate
```python
fielding_positions = ["slip", "point", "cover", "long-off"]
del fielding_positions[:]
print(fielding_positions)
```
Deleting the full slice empties the list without creating a new one. It is like turning to a fresh page while keeping the same notebook in hand.

`del` helps us keep only the moments that matter, so the Python scorebook stays neat and trustworthy.
