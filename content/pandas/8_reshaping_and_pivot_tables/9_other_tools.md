# Other Handy Reshaping Tools

- **`pivot_table(..., margins=True)`** adds row/column totals.
- **`stack(dropna=False)`** keeps empty combinations for consistent heatmaps.
- **`DataFrame.swaplevel()`** + `sort_index()` reorganises MultiIndexes before pivoting.
- **`pd.crosstab` with `margins=True`** for totals alongside frequency tables.
- **`groupby().agg` + `unstack()`** builds multi-metric tables in one chain:

```python
summary = (ball_log.groupby(["over", "batter"])
                     .agg(total_runs=("runs", "sum"), balls_faced=("runs", "count"))
                     .unstack("batter"))
```

Mix and match these tricks to keep producers, coaches, and analysts happy without duplicating calculations.
