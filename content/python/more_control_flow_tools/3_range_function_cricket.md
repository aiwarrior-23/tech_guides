# The `range()` Function: Setting Up Overs and Drills

`range()` produces a run of numbers—perfect for overs, ball counts, or training reps. Python treats it as a lightweight scoreboard that feeds loops.

## Counting balls in an over
```python
for ball in range(1, 7):
    print(f"Ball {ball}: ready to bowl")
```
`range(start, stop)` steps from the start number up to, but not including, the stop number—mirroring balls 1 through 6.

## Default start at zero
```python
for over in range(5):
    print(f"Simulated over index: {over}")
```
When you supply a single number, `range(stop)` starts at zero and stops just before the given value. Handy for zero-based indexes.

## Custom step values
```python
for score in range(50, 101, 10):
    print(f"Target milestone: {score}")
```
Adding a third argument changes the step. Here we jump through strike-rate milestones in tens.

## Counting backwards
```python
for runs_left in range(12, -1, -1):
    if runs_left in {12, 6, 0}:
        print(f"Check scoreboard: {runs_left} needed")
```
Negative steps let us count down—a common move when a chase tightens.

## Converting to a list when needed
```python
balls = list(range(1, 7))
print(balls)
```
`range()` objects are memory-friendly. Convert them to lists only when you truly need all the numbers at once.

## Using `range` with lengths
```python
commentary = ["dot", "single", "boundary"]
for index in range(len(commentary)):
    print(f"Ball {index + 1}: {commentary[index]}")
```
Mixing `range()` with `len()` lets us loop by position—useful when we must look ahead or behind in a list.

`range()` is the planner's friend, providing smooth numerical sequences that keep our cricket drills and simulations in order.
