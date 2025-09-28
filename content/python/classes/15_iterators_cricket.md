# Iterators: Ball-by-Ball Analysts

Iterators produce items one at a time, similar to an analyst feeding deliveries to the commentator without loading the entire innings at once.

## Building a simple iterator
```python
class Over:
    def __init__(self, balls):
        self.balls = balls

    def __iter__(self):
        return iter(self.balls)

for result in Over([1, 0, 4, 2, 1, 6]):
    print(result)
```
Implement `__iter__` to return an iterator (often by delegating to an iterable like a list).

## Custom iterator class
```python
class ScoreCountdown:
    def __init__(self, target):
        self.target = target

    def __iter__(self):
        return self

    def __next__(self):
        if self.target <= 0:
            raise StopIteration
        self.target -= 1
        return self.target
```
`__next__` delivers the next value and raises `StopIteration` to finish—just like completing the over.

Iterators keep data streaming smoothly without overwhelming the commentary desk.
