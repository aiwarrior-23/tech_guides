# Function Examples: Putting Special Parameters to Work

Let us mix positional-only, keyword-only, and default values to craft a function worthy of the dressing room whiteboard.

## Balanced signature
```python
def match_plan(team, /, opponent, *, venue, forecast="clear"):
    print(f"Team: {team}")
    print(f"Opponent: {opponent}")
    print(f"Venue: {venue}")
    print(f"Forecast: {forecast}")

match_plan("India", "Australia", venue="Chennai")
match_plan("India", "England", venue="Delhi", forecast="humid")
```
- `team` must be positional (before `/`).
- `opponent` can be positional or keyword (since it sits between `/` and `*`).
- `venue` and `forecast` must be keyword-only (after `*`).

This layout mirrors real teamwork: some details are fixed order, some flexible, and some must be called out by name.
