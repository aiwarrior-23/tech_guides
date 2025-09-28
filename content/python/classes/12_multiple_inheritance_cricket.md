# Multiple Inheritance: All-Rounders with Dual Coaching

Multiple inheritance allows a class to draw from more than one parent—like grooming an all-rounder with both batting and bowling coaches.

## Combining parents
```python
class BatterSkills:
    def practice_bat(self):
        print("Driving through covers")

class BowlerSkills:
    def practice_ball(self):
        print("Nailing yorkers")

class AllRounder(BatterSkills, BowlerSkills):
    pass

player = AllRounder()
player.practice_bat()
player.practice_ball()
```
The child class inherits methods from both parents, giving the player combined drill sets.

## Method Resolution Order (MRO)
Python determines which parent to consult first using the MRO. Inspect it via:
```python
print(AllRounder.__mro__)
```
Knowing the order helps prevent confusion when parents define methods with the same name.

Use multiple inheritance thoughtfully, just as coaches balance training schedules for two disciplines.
