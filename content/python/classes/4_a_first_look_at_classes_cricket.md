# A First Look at Classes: Designing a Squad Blueprint

Classes bundle data and behaviour just like a team management sheet summarises each player’s strengths.

## Simple class definition
```python
class Player:
    def __init__(self, name, role):
        self.name = name
        self.role = role

    def announce(self):
        print(f"{self.name} walks in as {self.role}.")

player = Player("Smriti", "opener")
player.announce()
```
The class defines two things:
- Attributes (`name`, `role`) describing the player.
- Methods (`announce`) representing actions they can perform.

This blueprint approach keeps related data and behaviour together, mirroring how team sheets are organised.
