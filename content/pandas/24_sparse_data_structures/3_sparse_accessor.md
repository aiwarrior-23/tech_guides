# Sparse Accessor

Use the `.sparse` accessor for info and conversions.

```python
sparse_df['runs'].sparse.density      # proportion of non-fill values
sparse_df.sparse.to_dense()           # back to dense
```

Density helps evaluate whether sparse storage makes sense.
