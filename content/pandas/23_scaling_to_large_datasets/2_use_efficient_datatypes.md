# Use Efficient Datatypes

- Convert strings to categoricals.
- Downcast integers/floats (`pd.to_numeric(..., downcast='unsigned')`).
- Prefer nullable dtypes (`Int8`, `boolean`) over `object` when appropriate.

```python
df['over'] = df['over'].astype('uint8')
df['bowler'] = df['bowler'].astype('category')
```

These tweaks slash memory footprint, allowing more matches in RAM.
