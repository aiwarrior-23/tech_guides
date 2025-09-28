# Odds and Ends: Extra Notes from the Pavilion

The class chapter wraps up with a few miscellaneous tips—small but valuable, like the physio’s reminders before players step out.

## Introspection helpers
Functions such as `isinstance()` and `issubclass()` confirm type relationships, ensuring you treat wicketkeepers differently from fast bowlers when needed.

## Dynamically creating classes
```python
DynamicTeam = type("DynamicTeam", (), {"city": "Delhi"})
print(DynamicTeam.city)
```
Using `type` as a constructor builds classes on the fly, useful for plugin systems that load franchise data at runtime.

## Data classes and namedtuples
Modern helpers like `dataclasses.dataclass` or `collections.namedtuple` reduce boilerplate when you only need lightweight containers for stats.

These odds and ends keep your class toolkit well-stocked for unexpected match-day requirements.
