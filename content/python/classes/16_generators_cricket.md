# Generators: Lazy Highlights Packages

Generators let you yield values on demand, perfect for streaming highlights ball by ball instead of preparing the entire montage upfront.

## Generator function
```python
def boundary_reel(innings):
    for ball, runs in enumerate(innings, start=1):
        if runs >= 4:
            yield f"Ball {ball}: {runs} runs"

for clip in boundary_reel([1, 4, 0, 6, 2]):
    print(clip)
```
`yield` pauses the function, resuming on the next request—exactly how highlight operators queue clips during live coverage.

## Generator expressions
```python
innings = [1, 0, 4, 6, 1]
clips = (f"Ball {i}: boundary" for i, runs in enumerate(innings, start=1) if runs >= 4)
```
Generator expressions create lightweight, one-line generators ideal for quick filters.

Generators keep data pipelines memory-friendly, letting analysts focus on the next critical moment.
