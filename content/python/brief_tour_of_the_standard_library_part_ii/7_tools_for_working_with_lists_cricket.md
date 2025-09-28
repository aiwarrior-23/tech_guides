# Tools for Working with Lists: Selection Committee Utilities

`collections` and `itertools` offer powerful helpers for processing sequences—ideal for selection committees balancing squads.

## `collections.deque`
```python
from collections import deque

queue = deque(["Rohit", "Gill", "Iyer"])
queue.append("Rahul")
queue.popleft()  # Rohit faces first
```
`deque` provides fast appends and pops from both ends, perfect for batting orders.

## `itertools` combinations
```python
from itertools import combinations

for pair in combinations(["Gill", "Iyer", "Surya"], 2):
    print("Potential partnership:", pair)
```
`combinations` suggests pairing possibilities without duplicates.

These tools simplify list manipulation, letting analysts explore playing XIs efficiently.
