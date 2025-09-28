# String Pattern Matching: Spotting Signals in Commentary

The `re` module searches text using regular expressions, handy for scanning commentary logs, scorecards, or data feeds.

## Finding boundaries in commentary
```python
import re

log = "1, 4, 0, 6, 1"
print(re.findall(r"[46]", log))
```
This pattern picks out fours and sixes, letting you quickly count big hits.

## Extracting player names
```python
entry = "Gill c Smith b Starc 82"
match = re.match(r"(?P<batter>\w+) c (?P<fielder>\w+) b (?P<bowler>\w+)", entry)
print(match.group("batter"))
```
Named groups capture specific pieces of information, keeping parsing clear.

Regular expressions give you scalpel-like precision when mining cricket text.
