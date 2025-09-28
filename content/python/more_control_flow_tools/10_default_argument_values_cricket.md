# Default Argument Values: Standard Field Placements

Default arguments supply sensible values when the caller does not specify them—like starting with a default slip cordon unless the captain says otherwise.

## Setting defaults
```python
def field_setup(format="ODI", slips=2, gully=1):
    print(f"Format: {format}, slips: {slips}, gully: {gully}")

field_setup()
field_setup(slips=3)
```
If the caller omits an argument, Python uses the value defined in the function header. Callers can still override any default they need.

## Order matters
```python
def match_brief(venue, toss="won", decision="bat"):
    print(f"At {venue}, toss {toss}, decision {decision}")

match_brief("Mumbai")
```
Non-default parameters (like `venue`) must come before defaults. Otherwise Python would not know which value to plug where.

## Beware of mutable defaults
```python
def add_to_strategy(play, plays=[]):
    plays.append(play)
    return plays

first = add_to_strategy("Yorker")
second = add_to_strategy("Bouncer")
print(first)
print(second)
```
Using a list (or any mutable object) as a default can surprise you because Python creates it once and reuses it. Here both calls share the same list.

### Fixing the mutable default trap
```python
def safe_add_to_strategy(play, plays=None):
    if plays is None:
        plays = []
    plays.append(play)
    return plays

print(safe_add_to_strategy("Yorker"))
print(safe_add_to_strategy("Bouncer"))
```
By defaulting to `None` and creating a new list inside the function, each call gets a fresh playbook.

Default arguments keep our functions user-friendly while preventing the need to repeat common match settings.
