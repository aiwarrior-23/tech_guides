# Scopes and Namespaces Example: Passing Signals Between Coaches

Nested functions demonstrate how scopes interact, much like assistant coaches passing messages to the head coach.

```python
def head_coach():
    game_plan = "pace attack"

    def bowling_coach():
        nonlocal game_plan
        game_plan = "mix spin"
        print("Bowling coach adjusts plan to", game_plan)

    bowling_coach()
    print("Head coach final plan:", game_plan)

head_coach()
```
- `game_plan` lives in the `head_coach` namespace.
- `nonlocal` lets `bowling_coach` modify it, just like an assistant influencing the chief strategy.
- Without `nonlocal`, the change would affect only a local copy inside `bowling_coach`.

This small example shows how scope keywords help manage shared decisions in layered setups.
