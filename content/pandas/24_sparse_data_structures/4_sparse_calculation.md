# Calculations on Sparse Data

Arithmetic stays sparse when possible.

```python
sparse_totals = sparse_df['runs'] + sparse_df['extras']
sparse_totals
```

Operations fallback to dense arrays when necessary (e.g., multiplication). Monitor memory usage with `memory_usage(deep=True)` to confirm savings.
