# More on Lists: Managing the Cricket Score Sheet

Lists are the scorer's notebook lines. They can juggle batting orders, ball-by-ball notes, and tidy summaries without smudging any ink.

## Building the opening lineup (creating and slicing)
```python
batters = ["Rohit", "Gill", "Kohli", "Rahul", "Hardik"]
openers = batters[:2]
finishers = batters[-2:]
print(openers)
print(finishers)
```
Square brackets collect names in order, and slices `[:]` let us copy or focus on a section, just like skimming the top or bottom of the lineup sheet.

## Updating the squad list
```python
bench = ["Ishan", "Surya"]
batters.extend(bench)          # add a group at once
batters.insert(3, "Iyer")      # slot in at a precise spot
print(batters)
```
`extend()` is inviting the entire bench to pad up, while `insert()` is slipping a player into a chosen slot without shuffling the whole order manually.

## Removing entries different ways
```python
batters.remove("Rahul")        # drop by name once
wicket = batters.pop()          # last player steps aside
first_out = batters.pop(0)      # opener heads back to the pavilion
del batters[2]                  # fix a mistaken entry
print(batters)
```
Depending on the situation we can clear a name by value, by location, or simply trim from the front or back of the queue.

## Stacks and queues in action
```python
latest_events = []
latest_events.append("Ball 1: dot")
latest_events.append("Ball 2: single")
latest_events.append("Ball 3: six over long-on")
last_ball = latest_events.pop()
print(last_ball)
print(latest_events)

next_batters = ["Rohit", "Gill", "Kohli"]
first_in_line = next_batters.pop(0)
next_batters.append("Rahul")
print(first_in_line)
print(next_batters)
```
Lists happily imitate both stacks (last-in-first-out) and queues (first-in-first-out) so our updates arrive in the right order.

## Quick lookups and tallies
```python
balls = [1, 0, 4, 2, 6, 1]
print(4 in balls)               # membership check
print(balls.count(1))           # how many singles?
print(balls.index(6))           # first boundary ball position
```
Membership, counting, and indexing answer common scorer questions: Did we hit a four? How many singles? When did that six arrive?

## Sorting and reversing the highlights
```python
highest_scores = [88, 42, 67, 105]
highest_scores.sort()           # sort in place
print(highest_scores)
print(sorted(highest_scores, reverse=True))  # leave original untouched
highest_scores.reverse()
print(highest_scores)
```
`sort()` polishes the list directly, while `sorted()` hands us a fresh ordered copy. `reverse()` flips the list without comparing values—perfect for replaying the chase backwards.

## Copying versus sharing pages
```python
team_sheet = batters.copy()
captains_list = batters        # same notebook!
batters.append("Samson")
print(team_sheet)              # stays old
print(captains_list)           # reflects the change
```
`copy()` (or slicing `batters[:]`) gives a new list. Assigning straight across just hands the same page to another person, so every scribble shows up everywhere.

## Combining lists like overs
```python
powerplay = [6, 4, 1]
middle_overs = [1, 1, 2]
full_innings = powerplay + middle_overs
repeat_drill = ["Yorker"] * 3
print(full_innings)
print(repeat_drill)
```
`+` stitches overs together, while `*` repeats a drill or chant multiple times.

## Comprehensions: quick summaries with extra flavour
```python
balls = [1, 0, 4, 2, 6, 1]
cheer_lines = [f"Ball {i + 1}: {runs} runs" for i, runs in enumerate(balls)]
pressure_balls = [runs for runs in balls if runs == 0]
print(cheer_lines)
print(pressure_balls)
```
One-liners convert raw numbers into commentary and can filter for dot balls or other moments without writing full loops.

## Nested comprehensions for over-by-over view
```python
innings = [
    [1, 0, 4, 2, 1, 0],   # Over 1
    [6, 1, 1, 0, 2, 4],   # Over 2
    [0, 0, 1, 1, 1, 2],   # Over 3
]
over_totals = [sum(over) for over in innings]
scoreboard = [f"Over {i + 1}: {runs} runs" for i, runs in enumerate(over_totals)]
all_runs = [runs for over in innings for runs in over]
print(scoreboard)
print(all_runs)
```
By nesting loops inside a comprehension we can summarise each over and flatten the innings for deeper analysis.

Lists give us the flexibility to capture every ball, tidy up mistakes, and produce polished summaries without ever leaving Python.
