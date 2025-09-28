# Old Style String Formatting: Legacy Broadcast Console

The `%` operator was the earlier way to embed values inside strings, similar to legacy broadcast consoles still used in some commentary boxes.

## Basic placeholders
```python
batter = "Rahul"
runs = 67
balls = 45
line = "%s knocks %d off %d balls" % (batter, runs, balls)
print(line)
```
`%s` fits any object using `str()`, while `%d` expects an integer.

## Floats with precision
```python
economy = 32 / 5
print("Bowling economy: %.2f" % economy)
```
`%.2f` formats the number to two decimal places like other modern methods.

## Mixing names via dictionaries
```python
update = "%(bowler)s finishes with %(wickets)d wickets" % {
    "bowler": "Bumrah",
    "wickets": 3,
}
print(update)
```
You can pass a mapping to support named placeholders.

Old style formatting still surfaces in older codebases. Understanding it helps you interpret legacy match-analysis scripts.
