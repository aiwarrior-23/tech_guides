# Sets: Tracking Unique Cricket Moments

Sets ignore duplicates and focus on what is different. They are perfect for spotting fresh bowlers, boundary zones, or rare match events without counting anything twice.

## Turning ball-by-ball notes into unique names
```python
balls = ["Rohit", "Gill", "Gill", "Rohit", "Sky", "Sky"]
unique_batters = set(balls)
print(unique_batters)
print(len(unique_batters))
```
`set()` strips repeat appearances instantly, so we know the number of faces that appeared in the over.

## Adding, updating, and removing entries
```python
boundary_zones = {"cover", "mid-wicket"}
boundary_zones.add("straight")          # single addition
boundary_zones.update({"square", "fine-leg"})
print(boundary_zones)

boundary_zones.discard("cover")          # quiet removal
# boundary_zones.remove("deep")          # would raise KeyError if missing
popped = boundary_zones.pop()             # remove an arbitrary element
print(popped)
print(boundary_zones)
```
`add()` and `update()` log fresh hitting areas. `discard()` is a gentle eraser, while `remove()` insists the item exists. `pop()` yanks an arbitrary entry—a reminder that sets are unordered boxes.

## Classic set plays: union, intersection, difference
```python
match_one = {"hat-trick", "super over", "fifty"}
match_two = {"super over", "direct hit", "fifty"}
print(match_one | match_two)              # union: every highlight
print(match_one & match_two)              # intersection: shared magic
print(match_one - match_two)              # difference: only in match one
print(match_one ^ match_two)              # symmetric difference: unique to each
```
The operators `|`, `&`, `-`, and `^` feel like fielding tactics—combine, overlap, subtract, or spot the odd moments out.

## In-place updates keep the same scorebook
```python
shared_highlights = match_one.copy()
shared_highlights.intersection_update(match_two)
match_one.update({"100 partnership"})
match_two.difference_update({"direct hit"})
print(shared_highlights)
print(match_one)
print(match_two)
```
These methods edit the original set rather than building a new one, just like scribbling on the same chalkboard instead of fetching another.

## Checking subset, superset, and disjoint relationships
```python
powerplay_bowlers = {"Shami", "Siraj"}
full_attack = {"Shami", "Siraj", "Bumrah"}
print(powerplay_bowlers <= full_attack)   # subset check
print(full_attack.issuperset(powerplay_bowlers))
print(powerplay_bowlers.isdisjoint({"Kuldeep"}))
```
Subset and superset checks confirm if one set is contained in another. `isdisjoint()` tells us when two squads share nobody at all.

## Copying and clearing the notebook
```python
fielding_positions = {"slip", "point", "cover"}
copy_of_positions = fielding_positions.copy()
fielding_positions.clear()
print(fielding_positions)
print(copy_of_positions)
```
`copy()` hands us a duplicate box of positions, and `clear()` empties the original so we can start fresh between innings.

## Set comprehensions build new views fast
```python
balls = [1, 0, 4, 2, 1, 6, 0]
scoring_shots = {runs for runs in balls if runs >= 4}
print(scoring_shots)
```
A set comprehension gives a unique collection of boundaries from raw data in no time.

## Freezing a set with `frozenset`
```python
powerplay_rules = frozenset({"two fielders outside circle", "six overs"})
print(powerplay_rules)
# powerplay_rules.add("new rule")  # would fail: frozensets are immutable
```
`frozenset` behaves like a set but cannot be changed, which is perfect for fixed rules or records we must protect.

Sets help us filter the noise, compare match stories, and keep unique cricket moments front and centre.
