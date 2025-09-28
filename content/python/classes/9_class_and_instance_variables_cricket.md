# Class and Instance Variables: Team Rules vs Personal Stats

Class variables store data shared by the whole squad, while instance variables capture each player’s individual record.

## Shared class variable
```python
class Team:
    coach = "Rahul Dravid"  # class variable

    def __init__(self, name):
        self.name = name

player1 = Team("Gill")
player2 = Team("Rohit")
print(player1.coach)
print(player2.coach)
```
All players see the same `coach` value.

## Instance-specific values
```python
player1.average = 55.3
player2.average = 49.7
print(player1.average)
print(player2.average)
```
Each player keeps personal stats without affecting teammates.

## Overriding class variables per instance
```python
player1.coach = "Lara"
print(player1.coach)      # Lara
print(Team.coach)         # Rahul Dravid
```
Assigning to the instance creates an instance attribute, leaving the class-level value intact.

This distinction mirrors team policies versus individual performance numbers.
