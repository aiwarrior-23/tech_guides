# Command Line Arguments: Taking Signals from the Skipper

The `sys` and `argparse` modules let scripts read command-line inputs—like a coach receiving final instructions before hitting run.

## Basic argument list
```python
import sys

script, opponent = sys.argv
print(f"Preparing report for {opponent}")
```
`sys.argv` provides raw arguments, useful for quick-and-dirty utilities.

## Friendly command-line parser
```python
import argparse

parser = argparse.ArgumentParser(description="Generate match preview")
parser.add_argument("opponent")
parser.add_argument("--venue", default="home")
args = parser.parse_args()
print(f"Playing {args.opponent} at {args.venue}")
```
`argparse` handles help text, defaults, and type conversion—granting your script professional polish.

Command-line arguments make automation flexible, letting analysts tweak inputs without editing code.
