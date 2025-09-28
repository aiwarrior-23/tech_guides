# Python as a Scorekeeper: Runs with Numbers

Welcome to our first Python lesson. Think of Python as the friend who keeps score during a backyard cricket match. Instead of punching numbers into a calculator, we will let Python track runs, balls, and run rate for us.

## Counting runs by hand (integers)
```python
player1_runs = 34
player2_runs = 28
team_total = player1_runs + player2_runs
print(team_total)
```
Python adds the runs just like we would on a paper scoreboard. `34 + 28` becomes `62`, so we instantly know how many runs our top batters have put together.

## When overs bring decimals (floating point numbers)
```python
total_runs = 107
overs_bowled = 17.4  # 17 overs and 4 balls, written in the scorebook style
run_rate = total_runs / overs_bowled
print(run_rate)
```
Division turns the raw numbers into something more useful: the run rate. Here, Python tells us how quickly the team is scoring. (If you prefer to work in balls, replace `17.4` with `104 / 6` to avoid the cricket-style decimal.)

## Updating the score on the fly
```python
current_runs = 145
runs_this_ball = 4
current_runs += runs_this_ball
print(current_runs)
```
The `+=` shortcut says “add the new runs to the current total.” It mirrors that satisfying moment when the scorer scribbles an extra boundary into the book.

## Quick checks with the remainder operator
```python
balls_bowled = 97
balls_in_over = 6
full_overs = balls_bowled // balls_in_over
remaining_balls = balls_bowled % balls_in_over
print(full_overs)
print(remaining_balls)
```
`//` gives us the completed overs, while `%` answers the common question: “How many balls are left in this over?”

## Why this matters
By treating Python as a scorekeeper, we learn how numbers behave inside the language. Once you are comfortable juggling runs and overs, you will be ready to let Python crunch more complex cricket stats—or help with everyday number chores.
