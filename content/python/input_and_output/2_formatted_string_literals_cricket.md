# Formatted String Literals: Quickfire Commentary

Formatted string literals (f-strings) let you mix text and variables in one breath—the way a commentator slips stats into a sentence mid-over.

## Straightforward substitution
```python
runs = 78
balls = 52
print(f"Gill races to {runs} off {balls} balls!")
```
Place expressions inside `{}` and Python evaluates them on the spot.

## Inline calculations
```python
target = 182
runs_needed = 47
overs_left = 5
print(f"Require {runs_needed} with {overs_left} overs left—rate {runs_needed / overs_left:.1f}")
```
Any valid expression can live inside the braces, making quick math part of the same message.

## Formatting and padding
```python
bowler = "Kuldeep"
economy = 6.437
print(f"{bowler:>10} | Econ: {economy:5.2f}")
```
Alignment and precision specifiers keep a live score ticker tidy without leaving f-strings.

F-strings are the captain’s go-to for crisp, context-aware updates during a chase.
