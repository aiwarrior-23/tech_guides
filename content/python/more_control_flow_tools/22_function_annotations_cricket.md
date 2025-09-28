# Function Annotations: Labeling the Strategy Sheet

Function annotations let us label parameter and return types. They do not enforce rules at runtime, but they act as helpful notes for teammates, linters, and type checkers.

## Annotating inputs and outputs
```python
def power_score(runs: int, balls: int) -> float:
    return (runs / balls) * 100

print(power_score(45, 25))
```
`runs: int` suggests the type we expect, and `-> float` signals the return value. Tools like `mypy` can verify these hints.

## Using custom types
```python
from typing import Dict, Tuple

ScoreCard = Dict[str, Tuple[int, int]]  # name -> (runs, balls)

def top_striker(card: ScoreCard) -> str:
    return max(card, key=lambda name: card[name][0])
```
Aliases describe complex structures so readers know the format without scanning every line.

## Annotating with literals or callables
```python
from typing import Literal, Callable

Weather = Literal["clear", "cloudy", "rain"]

def choose_bowler(condition: Weather, advisor: Callable[[Weather], str]) -> str:
    return advisor(condition)
```
Annotations can point to precise allowed values or other function signatures, keeping the independence between modules clean.

Function annotations are the labels on our tactical sheet. They do not change gameplay on their own, but they make sure everyone reads the plan the same way.
