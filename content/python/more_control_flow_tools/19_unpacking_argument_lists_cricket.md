# Unpacking Argument Lists: Sharing the Coach's Notes

Unpacking lets us take an existing list or dictionary and spread it into function arguments—like handing the analyst's sheet straight to the captain without rewriting it.

## Unpacking positional arguments with `*`
```python
def opening_combo(striker, non_striker):
    print(f"Striker: {striker}, Non-striker: {non_striker}")

pair = ["Smriti", "Shafali"]
opening_combo(*pair)
```
The `*` operator expands the list into separate positional arguments, keeping the order intact.

## Unpacking keyword arguments with `**`
```python
def match_summary(opponent, venue, result):
    print(f"Played against {opponent} at {venue} and {result}")

data = {"opponent": "Australia", "venue": "Mumbai", "result": "won"}
match_summary(**data)
```
`**` spreads the dictionary so each key-value pair maps to a matching parameter name.

## Mixing manual and unpacked arguments
```python
def bowling_plan(format, powerplay, death):
    print(f"Format: {format}, Powerplay overs: {powerplay}, Death overs: {death}")

plan = {"powerplay": 3, "death": 2}
bowling_plan("T20", **plan)
```
We can combine regular arguments with unpacked ones to keep calls both concise and explicit.

Unpacking saves time and reduces typos—pass the whole note, and Python will route each detail to the right slot.
