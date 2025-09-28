# Python Scopes and Namespaces: Dressing Rooms Within the Stadium

Namespaces act like different dressing rooms: local, nonlocal, global, and built-in. Names live in these spaces depending on where they are declared.

## Local scope
```python
def strategy():
    plan = "attack"
    print(plan)
```
`plan` exists only inside `strategy`, much like a huddle inside the dugout.

## Global scope
```python
venue = "Mumbai"

def announce():
    print(venue)
```
`venue` lives at module level, visible to any function in the same file.

## Built-in scope
Functions like `len` come from Python’s built-in namespace—similar to rules enforced by the ICC regardless of venue.

Understanding scopes ensures each piece of information is sourced from the right dressing room.
