# Keyword Arguments: Calling the Shots by Name

Keyword arguments let callers label each input, removing confusion about batting order. It is like telling the analyst, "Give me the strike rate for Gill, not just the second player in the list."

## Mixing positional and keyword arguments
```python
def partnership_report(team, batter_one, batter_two):
    print(f"{team}: {batter_one} & {batter_two}")

partnership_report("India", batter_two="Rahul", batter_one="Rohit")
```
By naming the parameters, we can supply them in any order. Positional arguments such as `"India"` must still come first.

## All-keyword calls improve readability
```python
def chase_status(runs_needed, overs_left, wickets):
    print(f"Need {runs_needed} runs from {overs_left} overs with {wickets} wickets left")

chase_status(runs_needed=72, overs_left=8, wickets=8)
```
Labelled inputs read like a clear scoreboard, reducing mix-ups.

## Keyword-only scenarios
```python
def bowling_change(*, bowler, over):
    print(f"Over {over}: bring on {bowler}")

bowling_change(bowler="Kuldeep", over=12)
```
Placing `*` in the parameter list forces callers to use keywords for everything that follows—ideal when clarity matters more than brevity.

## Passing dictionaries as keyword arguments
```python
def update_stats(player, runs, wickets):
    print(f"{player}: {runs} runs, {wickets} wickets")

score = {"player": "Harman", "runs": 75, "wickets": 0}
update_stats(**score)
```
`**` expands a dictionary into keyword arguments, just like unfolding a detailed stat sheet for the scorer.

Keyword arguments make function calls self-explanatory, ensuring everyone knows exactly which detail they are changing.
