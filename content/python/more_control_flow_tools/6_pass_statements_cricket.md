# `pass` Statements: Holding the Line for Future Plans

`pass` keeps the structure in place when we do not have tactics to run yet—like telling a fielder to "stay alert" while waiting for the coach's signal.

## Placeholder inside control flow
```python
for player in ["Rohit", "Gill", "Kohli"]:
    if player == "Gill":
        pass  # strategy to be decided in team meeting
    else:
        print(f"Current plan ready for {player}")
```
`pass` satisfies Python's need for a statement, even though we have no immediate action for Gill.

## Building empty function shells
```python
def powerplay_strategy(team):
    pass  # to be filled after video analysis
```
We can sketch the function signature now, then revisit it later with real logic.

## Creating minimal classes
```python
class ThirdUmpireTools:
    pass  # features will arrive after tech review
```
`pass` reserves space for future methods while keeping the class syntactically valid.

Avoid leaving `pass` in finished code, but during early drafts it keeps the shape of the plan without forcing rushed decisions.
