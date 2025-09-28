# Manual String Formatting: DIY Scoreboard Tinkering

Manual formatting uses concatenation and old helpers like `repr()` to build strings piece by piece. It is like hand-drawing the scoreboard when a digital screen fails.

## Concatenation basics
```python
batter = "Smriti"
runs = 78
balls = 52
line = batter + " scores " + str(runs) + " off " + str(balls)
print(line)
```
We convert numbers to strings and glue them together. It works, but becomes messy for longer phrases.

## Using `join()` for batch assembly
```python
parts = ["Over 18:", "4", "1", "dot", "6"]
print(" ".join(parts))
```
`join()` gathers a list of commentary snippets with a chosen separator, keeping spacing consistent.

## `repr()` for debugging
```python
entry = "Yorker outside off"
print("Notebook entry:", repr(entry))
```
`repr()` reveals escape sequences and quotes—handy when you store raw notes with newline characters.

Manual formatting is serviceable in a pinch, but when the match heats up, newer tools keep things cleaner.
