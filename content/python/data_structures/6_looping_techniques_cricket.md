# Looping Techniques: Walking Through the Innings

Loops help us read every ball, over, or stat without missing a beat. Python gives us handy patterns to keep the tour smooth.

## Basic `for` loop over balls
```python
balls = [1, 0, 4, 2, 6, 1]
for runs in balls:
    print(f"Runs this ball: {runs}")
```
We step through each ball and say what happened. No manual counting needed.

## Looping with index using `enumerate`
```python
for ball_number, runs in enumerate(balls, start=1):
    print(f"Ball {ball_number}: {runs} runs")
```
`enumerate()` gives the ball number alongside the runs, saving us from juggling a counter.

## Looping two lists together with `zip`
```python
strikers = ["Gill", "Gill", "Kohli"]
results = [4, 2, 1]
for player, runs in zip(strikers, results):
    print(f"{player} scores {runs} runs")
```
`zip()` ties the two lists into neat pairs so we can read player and result side by side.

## Sorted loops for tidy summaries
```python
score_by_over = {"Over 3": 7, "Over 1": 5, "Over 2": 9}
for over in sorted(score_by_over):
    print(f"{over}: {score_by_over[over]} runs")
```
Sorting the keys gives us a clean story even if the entries were added out of order.

With these loop tricks, Python walks us through the innings like an expert commentator who never loses the plot.
