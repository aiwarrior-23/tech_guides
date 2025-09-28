# Defining Functions: Designing Repeatable Match Plans

Functions let us package a cricket strategy into a reusable playbook. Each function has a name, inputs, and a body describing the tactic.

## The basic shape
```python
def required_run_rate(target, overs_left, wickets_in_hand):
    pressure = target / overs_left
    print(f"Need {pressure:.2f} runs per over with {wickets_in_hand} wickets left")
```
`def` introduces the function name, parentheses define the inputs, and the indented block captures the recipe.

## Calling a function
```python
required_run_rate(72, 6, 7)
```
We call the function by using its name followed by parentheses containing the arguments—much like asking the analyst for a quick calculation.

## Returning a value
```python
def economy_rate(runs_conceded, overs_bowled):
    return runs_conceded / overs_bowled

print(economy_rate(32, 4))
```
`return` hands back a result to the caller. Here we store the bowler’s economy for later comparisons.

## Early returns for smart exits
```python
def select_powerplay_bowler(pitch, wind):
    if pitch == "green":
        return "Siraj"
    if wind > 20:
        return "Bumrah"
    return "Axar"
```
Multiple `return` statements let the function choose the right bowler and head back to the caller without running the rest of the code.

## Docstring and comments (quick teaser)
```python
def pep_talk(name):
    """Give the batter a quick boost before stepping out."""
    print(f"{name}, trust your shots and back yourself!")
```
A string right after the function definition becomes the docstring—Python stores it so teammates can call `help(pep_talk)` and read what it does.

Functions turn repeated match-day routines into tidy, reusable scripts, keeping our strategy sharp and consistent.
