# Positional-Only Parameters: Fixed Batting Order

Positional-only parameters force callers to supply values by position, not by name—just like sticking to an announced batting order without negotiating.

## Using `/` in the signature
```python
def strike_rotation(striker, non_striker, /, overs_left):
    print(f"Striker: {striker}, Non-striker: {non_striker}, Overs left: {overs_left}")

strike_rotation("Smriti", "Shafali", 12)
```
Everything before `/` must be passed positionally. Callers cannot say `striker="Smriti"`; they must respect the order.

## Why enforce positional-only?
- To mirror built-in functions like `math.pow` where names would be confusing.
- To avoid leaked internal parameter names that might change later.
- To keep calls concise when the meaning is obvious from traditional order.

Positional-only parameters lay down the law: follow the batting card as written.
