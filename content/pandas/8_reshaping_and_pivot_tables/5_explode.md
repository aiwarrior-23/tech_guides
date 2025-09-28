# `explode()`: One Row Per Event

When a column stores lists (e.g., boundaries per over), `explode` flattens them so each event becomes a row.

```python
boundaries = pd.DataFrame({
    "over": [1, 2, 3],
    "batter": ["Rohit", "Gill", "Virat"],
    "boundary_shots": [[4], [4, 6], []]
})

boundaries.explode("boundary_shots")
```

Combine with `dropna()` to remove empty explosions, then aggregate by batter to see who dominated.
