# Private Variables: Locker Keys for Sensitive Data

Python uses name mangling (double underscores) to signal attributes that should stay internal—like keeping fitness reports locked in the physio’s cabinet.

## Declaring a “private” attribute
```python
class PlayerProfile:
    def __init__(self, name):
        self.name = name
        self.__fitness_score = 92
```
`__fitness_score` is automatically renamed to `_PlayerProfile__fitness_score`, discouraging casual access.

## Access through methods
```python
    def get_fitness(self):
        return self.__fitness_score
```
Providing methods keeps control over who sees the sensitive data.

## Accessing intentionally (not recommended)
```python
profile = PlayerProfile("Gill")
print(profile._PlayerProfile__fitness_score)
```
You *can* reach the mangled name, but it signals that you are bypassing safeguards—similar to unlocking the cabinet without permission.

Private variables promote discipline and prevent accidental tampering with critical stats.
