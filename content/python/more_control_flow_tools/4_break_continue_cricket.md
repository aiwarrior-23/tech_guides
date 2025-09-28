# `break` and `continue`: Adjusting the Over Mid-Stream

`break` and `continue` let a loop react instantly to surprises—just like a bowler changing plans mid-over.

## Stopping an over early with `break`
```python
balls = [1, 0, "W", 4, 1, 1]
for ball in balls:
    if ball == "W":
        print("Wicket! Over ends early due to rain break")
        break
    print(f"Ball result: {ball}")
```
When the wicket (or rain) arrives, `break` exits the loop entirely. No more balls are processed.

## Skipping a ball with `continue`
```python
balls = [1, "No Ball", 4, 0]
for ball in balls:
    if ball == "No Ball":
        print("Reset, free hit coming")
        continue
    print(f"Legal delivery outcome: {ball}")
```
`continue` jumps to the next iteration, skipping whatever code remains in the loop body for that turn.

## Mixing both controls
```python
balls = [1, 0, "Wide", 2, "Retired", 4]
for ball in balls:
    if ball == "Retired":
        print("Batter leaves the field, stop processing")
        break
    if ball == "Wide":
        print("Wide ball, no change in strike")
        continue
    print(f"Runs added: {ball}")
```
We can skip wides but halt immediately if the batter retires hurt, mirroring real match interruptions.

`break` and `continue` keep our loops flexible, so Python responds to each delivery like a heads-up match official.
