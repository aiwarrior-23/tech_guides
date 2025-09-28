# Generator Expressions: Single-Line Highlight Filters

Generator expressions condense generator logic into a concise expression—like a producer marking boundaries in a single swipe on the timeline.

## Basic form
```python
innings = [1, 4, 0, 6, 2]
boundaries = (runs for runs in innings if runs >= 4)
for shot in boundaries:
    print(shot)
```
The parentheses create a generator without the need for `def` or `yield`.

## Combining with functions
```python
avg_strike_rate = sum(runs for runs in innings) / len(innings)
```
Generator expressions integrate smoothly with functions like `sum`, letting you calculate aggregate stats without intermediate lists.

## Nesting expressions
```python
overs = [[1, 0, 4], [6, 1, 2]]
all_runs = (run for over in overs for run in over)
print(list(all_runs))
```
You can nest loops just as you would in list comprehensions, but values are produced lazily.

Generator expressions keep data flows tight, ensuring you only compute highlights when the commentary desk needs them.
