# Class Definition Syntax: Setting Up the Team Roster

The syntax for defining a class outlines its name, base classes, and body—similar to filling in a roster template.

## Anatomy of a class
```python
class BowlingPlan(BasePlan):
    pitch_type = "dry"  # class attribute

    def __init__(self, bowler):
        super().__init__()
        self.bowler = bowler
```
Key parts:
- `class BowlingPlan(BasePlan):` sets the class name and optional parent.
- Attributes at the top (like `pitch_type`) belong to the class itself.
- Methods like `__init__` define behaviour and can call `super()` to reuse parent logic.

Understanding the syntax ensures every detail—from inheritance to attributes—lands in the right place.
