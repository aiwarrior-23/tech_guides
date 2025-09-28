# Inheritance: Passing Down the Team DNA

Inheritance lets a class reuse and extend another class’s behaviour, similar to how A-team strategies influence the junior squads.

## Basic inheritance
```python
class Player:
    def __init__(self, name):
        self.name = name

    def introduce(self):
        print(f"{self.name} is ready to play")

class Bowler(Player):
    def set_field(self):
        print("Setting attacking field")

seamer = Bowler("Renuka")
seamer.introduce()
seamer.set_field()
```
`Bowler` inherits `introduce` from `Player` while adding its own methods.

## Overriding parents
```python
class Spinner(Bowler):
    def set_field(self):
        print("Slip and short leg in place")
```
Child classes can override parent methods to tweak behaviour.

Inheritance keeps code organised while letting specialised roles flourish.
