# Reshaping: Presenting the Same Innings for Different Audiences

Coaches, commentators, and fans want the data in different layouts. pandas reshaping tools (`pivot`, `melt`, `stack`, etc.) reorganise the scoreboard without losing detail.

## Pivot for per-over summaries
```python
overs = score_by_ball.groupby("over").agg(
    runs_off_bat=("runs_off_bat", "sum"),
    deliveries=("ball", "count")
).reset_index()

overs.pivot_table(index="over", values="runs_off_bat")
```

## Melt wide columns into tidy rows
```python
boundary_split = innings[["runs", "fours", "sixes"]].reset_index().rename(columns={"index": "player"})
long_format = boundary_split.melt(id_vars="player", var_name="metric", value_name="value")
long_format.head()
```

## Stack/unstack for multi-level indexes
```python
stacked = long_format.set_index(["player", "metric"]).sort_index()
stacked_unstacked = stacked.unstack("metric")
stacked_unstacked
```

### Practical use-cases
- **Pivot:** produce a quick table for commentators showing runs per over.
- **Melt:** turn wide stat tables into tidy format ready for seaborn/plotly charts.
- **Stack/Unstack:** swap between multi-index Series and DataFrames when building advanced heatmaps.

Remember to reset the index (`.reset_index()`) before exporting or merging reshaped data.
