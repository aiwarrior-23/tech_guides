# Tuples and Sequences: Safe Snapshots of the Match

Tuples are frozen frames from the game—once noted, they will not move. Sequences (tuples, lists, strings, ranges) share handy moves that help us replay the action without smearing the scorecard.

## Creating snapshots
```python
opening_pair = ("Smriti", 42)
match_result = ("Mumbai", "wins", 7)
solo_highlight = ("Hat-trick by Shami",)  # trailing comma makes it a tuple
print(opening_pair)
print(solo_highlight)
```
Parentheses record a moment. Adding a trailing comma gives us a one-item tuple—perfect for a single headline that must stay unchanged.

## Unpacking the scoreboard
```python
player, runs = opening_pair
team, outcome, margin = match_result
print(f"{player} scored {runs} runs")
print(f"{team} {outcome} by {margin} runs")
```
Python spreads tuple values into friendly variables, just like a commentator reading the lines on a scorecard.

### Extended unpacking
```python
innings = ("Gill", 52, 38, 6, 2)  # name, runs, balls, fours, sixes
name, *numbers = innings
_, _, balls_faced, *boundary_counts = innings
print(numbers)
print(boundary_counts)
```
Using `*` captures “the rest of the over” so we can separate the headline name from the supporting stats with ease.

## Shared sequence tools
```python
partnership = (12, 18, 24, 10)
print(len(partnership))       # deliveries tracked
print(partnership[:2])        # first two overs
print(sum(partnership))       # total runs
print(min(partnership), max(partnership))
print(24 in partnership)
```
Functions like `len()`, `sum()`, `min()`, `max()`, and membership checks work across lists, tuples, and even strings, giving us quick summaries without changing any data.

## Tuple-only helpers
```python
over_summary = (1, 0, 1, 4, 0, 1)
print(over_summary.count(0))  # dot balls bowled
print(over_summary.index(4))  # position of the boundary
```
Tuples provide `.count()` and `.index()` to answer “how many” and “where” directly on the frozen record.

## Combining or repeating sequences
```python
first_session = ("Over 1", "Over 2")
second_session = ("Over 3", "Over 4")
full_session = first_session + second_session
powerplay_signal = ("Attack",) * 3
print(full_session)
print(powerplay_signal)
```
Concatenation `+` joins snapshots end to end, while `*` repeats a steady chant or strategy without retyping it.

## From lists to tuples and back
```python
bench_list = ["Ishan", "Surya", "Tilak"]
bench_tuple = tuple(bench_list)
updated_list = list(bench_tuple)
updated_list.append("Shardul")
print(bench_tuple)
print(updated_list)
```
`tuple()` locks a lineup, while `list()` reopens it for edits. Swap forms depending on whether you want the page nailed down or still scribble-friendly.

## Ordering without touching the original
```python
scores = (35, 82, 47, 58)
sorted_scores = sorted(scores)
print(scores)
print(sorted_scores)
```
`sorted()` accepts any sequence, returns a list, and leaves the original tuple untouched—ideal for viewing the innings from lowest to highest without rewriting the official record.

## Zipping sequences into tuples
```python
over_numbers = (1, 2, 3)
run_totals = (6, 12, 8)
summary = tuple(zip(over_numbers, run_totals))
print(summary)
for over, runs in summary:
    print(f"Over {over}: {runs} runs")
```
`zip()` pairs matching positions from multiple sequences, giving us ready-made tuples for over-by-over commentary.

## Range and strings are sequences too
```python
for ball in range(1, 7):
    print(f"Ball {ball}: ready to bowl")

chant = "Go India Go"
print(chant.split())
print(chant[:2])               # strings support slicing as well
```
`range()` powers tidy loops, and strings behave like sequences of characters, so the same slicing and length tricks apply across the board.

Tuples and their sequence cousins keep our cricket facts steady while providing every shortcut we need to read, slice, and broadcast the match story.
