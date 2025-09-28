# Use Chunking

Process files in chunks to avoid loading everything at once.

```python
chunks = pd.read_csv('ipl_ball_by_ball.csv', chunksize=500_000)
total_runs = sum(chunk['runs_off_bat'].sum() for chunk in chunks)
```

Store intermediate aggregates (parquet, feather) for faster reuse later.
