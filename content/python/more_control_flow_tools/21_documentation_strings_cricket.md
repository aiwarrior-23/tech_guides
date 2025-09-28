# Documentation Strings: Coach's Notes Inside the Code

Docstrings (documentation strings) are triple-quoted notes placed at the top of a function, class, or module. They explain the plan so anyone can call `help()` and understand the strategy without digging into the code.

## Adding a docstring to a function
```python
def powerplay_brief(over_limit):
    """Describe the approach during the powerplay overs."""
    print(f"Attack hard for the first {over_limit} overs")

help(powerplay_brief)
```
Running `help()` displays the docstring—like flipping open the coach’s notebook.

## Including arguments and returns
```python
def chase_calculator(target, overs_left, wickets):
    """Return required run rate information.

    Args:
        target: Runs still needed.
        overs_left: Overs remaining in the innings.
        wickets: Wickets in hand.
    Returns:
        Tuple containing (required_run_rate, aggression_level).
    """
    rate = target / overs_left
    aggression = "calm" if rate < 6 else "urgent"
    return rate, aggression
```
A detailed docstring outlines inputs, outputs, and behaviour—ideal for teammates joining the project mid-series.

## Module-level docstrings
```python
"""Strategies for night matches at Eden Gardens."""
```
Placing a string at the top of a file describes the module’s purpose, helping future analysts quickly assess whether it contains what they need.

Well-written docstrings keep the team aligned, even when the original architect is off coaching an A-team tour.
