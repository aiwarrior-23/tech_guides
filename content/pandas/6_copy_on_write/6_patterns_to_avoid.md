# Patterns to Avoid Under Copy-on-Write

1. **Mutating NumPy views** extracted from pandas objects without copying.
2. **Layering chained assignments**—they still create intermediate copies.
3. **Repeated in-place mutations on large slices** inside tight loops; CoW copies each time.
4. **Mixing CoW-on sections with legacy code** that assumes views—enforce the new pattern consistently within the team.

Stick to `.loc` / `.iloc` assignments, vectorised operations, and `assign()` for clarity and performance.
