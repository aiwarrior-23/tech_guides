# Class Objects: Strategy Boards on the Wall

A class itself is an object. You can inspect or modify it just like a big strategy board hung in the dressing room.

## Inspecting class attributes
```python
class Squad:
    city = "Mumbai"

print(Squad.city)
print(type(Squad))
```
The class object stores shared data (`city`) and reveals that its own type is `type`.

## Adding attributes dynamically
```python
Squad.coach = "Jhulan"
print(Squad.coach)
```
You can attach new information to the class on the fly, revising the board during team meetings.

Seeing classes as objects helps when you build factories, plugins, or dynamic scoreboards.
