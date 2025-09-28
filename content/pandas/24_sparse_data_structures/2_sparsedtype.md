# `SparseDtype`

Define sparse columns inside DataFrames.

```python
sparse_df = pd.DataFrame({
    'runs': runs.astype('Sparse[int]'),
    'extras': pd.Series([0, 0, 0, 1, 0, 0, 0], dtype='Sparse[int]')
})
```

Each column remembers its fill value (default `0`).
