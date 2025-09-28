# Interaction with `scipy.sparse`

Convert to SciPy sparse matrices for advanced linear algebra or storage.

```python
from scipy import sparse

csr = sparse_df.sparse.to_coo().tocsr()
csr
```

Use this when building machine-learning models (e.g., shot-type one-hot encodings) that integrate with scikit-learn, which accepts SciPy matrices.
