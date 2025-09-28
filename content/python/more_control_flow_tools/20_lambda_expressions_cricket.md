# Lambda Expressions: One-Line Tactics

Lambda functions capture a tiny strategy in a single line—ideal for quick filters, sorts, or score calculations.

## Sorting players by strike rate
```python
players = [
    {"name": "Sky", "strike_rate": 185},
    {"name": "Gill", "strike_rate": 145},
    {"name": "Rahul", "strike_rate": 132},
]
players.sort(key=lambda player: player["strike_rate"], reverse=True)
print(players)
```
The `lambda` grabs the strike rate from each dictionary, helping `sort()` order the list without defining a standalone function.

## Filtering power hitters
```python
scores = [68, 24, 95, 17, 52]
power_scores = list(filter(lambda run: run >= 50, scores))
print(power_scores)
```
`filter()` keeps only the innings that pass the lambda test—here, fifties and above.

## Quick calculations inside other functions
```python
def run_rate_per_ball(runs):
    per_ball = map(lambda total: total / 6, runs)
    return list(per_ball)

print(run_rate_per_ball([36, 48, 60]))
```
We squeeze the per-ball conversion directly into a lambda to keep the helper lightweight.

Use lambda expressions when the logic is short, obvious, and used only once. For anything bigger, stick with a named function so future analysts recognise it at a glance.
