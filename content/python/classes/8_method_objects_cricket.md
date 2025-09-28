# Method Objects: Specialised Drills for Each Player

When you access a method from an instance, Python binds the instance to the function, creating a method object—like a personalised drill sheet.

## Bound methods
```python
class Player:
    def motivate(self):
        return f"{self.name}, back your shots!"

player = Player()
player.name = "Harman"
pep_talk = player.motivate
print(pep_talk())
```
`pep_talk` remembers the `player` instance, so calling it automatically passes the player as `self`.

## Functions stored on the class
```python
print(Player.motivate)
```
Accessing the method via the class returns the raw function object; you must supply an instance manually if you call it.

Understanding method objects clarifies how Python keeps drills personalised for each player.
