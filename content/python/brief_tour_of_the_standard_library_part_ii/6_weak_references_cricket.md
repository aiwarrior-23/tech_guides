# Weak References: Temporary Scout Reports

The `weakref` module holds references to objects without preventing garbage collection—like keeping a note about a prospect without reserving them a permanent locker.

## Creating a weak reference
```python
import weakref

class Prospect:
    pass

player = Prospect()
tracker = weakref.ref(player)
print(tracker())  # Prospect object
```
As long as `player` exists, the weak reference returns it.

## Object disappears when no strong references remain
```python
del player
print(tracker())  # None
```
Once the main reference is gone, the weak reference returns `None`, preventing memory leaks in caches or registries.

Weak references are useful when you monitor objects temporarily, such as active UI panels or live tracking widgets.
