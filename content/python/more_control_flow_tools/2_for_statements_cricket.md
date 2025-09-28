# For Statements: Touring Every Ball of the Over

`for` loops are like commentators replaying each delivery. Python steps through a sequence and lets us react ball by ball.

## Looping through deliveries
```python
balls = [1, 0, 4, 2, 6, 1]
for runs in balls:
    print(f"Runs this ball: {runs}")
```
The loop visits each run value in order, just like the scorer reading the over aloud.

## Tracking the ball number with `enumerate`
```python
for ball_number, runs in enumerate(balls, start=1):
    print(f"Ball {ball_number}: {runs} runs")
```
`enumerate()` hands us the ball count alongside the runs, saving us from juggling a separate counter.

## Looping over players
```python
players = ["Rohit", "Gill", "Kohli"]
for batter in players:
    print(f"Next in: {batter}")
```
Any iterable works—names, field positions, even characters in a chant.

## Looping through dictionaries
```python
player_stats = {"Smriti": 65, "Harman": 48, "Jemimah": 32}
for name, runs in player_stats.items():
    print(f"{name} scored {runs}")
```
`items()` pairs each player with her tally, so the commentary has all the facts.

## Nesting loops for overs and balls
```python
innings = [
    [1, 0, 1, 4, 0, 1],
    [6, 1, 1, 0, 2, 4],
]
for over_number, over in enumerate(innings, start=1):
    over_total = 0
    for ball_number, runs in enumerate(over, start=1):
        over_total += runs
        print(f"Over {over_number}, Ball {ball_number}: {runs}")
    print(f"Over {over_number} total: {over_total}")
```
A loop inside a loop helps us narrate every ball and summarise the over in one pass.

With `for` loops, Python patiently walks us through the entire innings, never skipping a delivery.
