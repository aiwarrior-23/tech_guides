# Random Remarks: Field Notes on Class Behaviour

A few handy observations make class usage smoother—like scribbled notes from senior players.

## Attribute lookup order
When you access `player.coach`, Python first checks the instance, then the class, then parent classes. Think of it as consulting the player, then the team noticeboard, then the franchise manual.

## Mutable defaults caution
```python
class LineUp:
    def __init__(self, players=None):
        self.players = players or []
```
Avoid using mutable objects as default values to prevent players from sharing unintended data.

## `__slots__` to save memory
```python
class CompactPlayer:
    __slots__ = ("name", "role")
```
`__slots__` restricts allowed attributes and reduces memory—a trick useful when you track thousands of domestic players.

These remarks help you avoid common slip-ups while designing rich team models.
