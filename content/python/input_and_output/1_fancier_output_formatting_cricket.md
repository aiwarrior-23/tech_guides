# Fancier Output Formatting: Dressing the Scoreboard

Presentation matters when you display cricket stats. Python offers several tools to polish scorecards, run-rate tables, and commentary so they look match-ready.

## Aligning columns with format specs
```python
batters = [
    ("Smriti", 82, 55),
    ("Harman", 64, 48),
    ("Jemimah", 38, 29),
]
for name, runs, balls in batters:
    print(f"{name:<10} {runs:>3} ({balls:>2})")
```
Format specifiers arrange names left-aligned while runs and balls line up neatly to the right, just like a professional scoreboard.

## Controlling decimals for averages
```python
average = 452 / 9
print(f"Team average: {average:.2f}")
```
`:.2f` trims the number to two decimal places—perfect for run-rate summaries or economy figures.

## Adding thousands separators
```python
tour_attendance = 1265478
print(f"Crowd over the series: {tour_attendance:,}")
```
Commas make big numbers easy to read, helping fans grasp the scale of packed stadiums.

Fancier formatting turns raw stats into the kind of clean, readable insights analysts share on broadcast.
