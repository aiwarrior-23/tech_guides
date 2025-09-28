# Positional-or-Keyword Arguments: Flexible Batting Pairs

Most Python parameters can be passed by position or by name—the same way a coach might say "Send Rohit, then Gill" or "Send Gill after Rohit." Either phrasing works.

## Standard function definition
```python
def openers(striker, non_striker):
    print(f"Striker: {striker}, Non-striker: {non_striker}")

openers("Rohit", "Gill")          # positional
openers(non_striker="Gill", striker="Rohit")  # keyword
```
The parameters are defined without any special markers, so callers choose whichever style feels clearer.

## Mixing styles carefully
```python
def scoreboard(team, total, overs):
    print(f"{team}: {total}/{overs}")

scoreboard("India", overs=50, total=320)
```
Positional arguments must come before keyword ones, but the mix lets us emphasise key details as needed.

This default parameter style is the happy medium: flexible for the caller, yet easy to read when choices stay consistent.
