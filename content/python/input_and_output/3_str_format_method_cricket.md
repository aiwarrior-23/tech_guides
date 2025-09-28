# The `str.format()` Method: Flexible Score Templates

Before f-strings, teams leaned on `str.format()` to stitch runs, overs, and names into templated commentary. It remains handy when you need dynamic ordering or re-use of placeholders.

## Basic usage
```python
message = "{batter} brings up {milestone} with style!".format(
    batter="Harman",
    milestone="a fifty",
)
print(message)
```
Named placeholders make the sentence read naturally and allow arguments in any order.

## Reusing values
```python
summary = "{team} need {runs} runs in {overs} overs. {team} still have wickets in hand.".format(
    team="India",
    runs=42,
    overs=6,
)
print(summary)
```
The same placeholder name can appear multiple times, avoiding repeated arguments.

## Formatting numbers
```python
rate_line = "Required run rate: {rate:.2f}".format(rate=42 / 6)
print(rate_line)
```
Format specifiers sit after a colon inside the braces, mirroring f-string behaviour.

`str.format()` keeps your templates organised, especially when you prepare printable reports or commentary scripts.
