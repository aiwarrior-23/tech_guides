# Operations: Quick Maths for the Commentary Desk

With the dataset tidy, perform fast calculations—strike rates, boundary counts, economy projections—without breaking a sweat.

```python
# Strike rate and boundary runs
innings["strike_rate"] = innings["runs"] / innings["balls"] * 100
innings["boundary_runs"] = innings["fours"] * 4 + innings["sixes"] * 6
innings[["runs", "balls", "strike_rate", "boundary_runs"]].round(1)
```

## Vectorised ratios and per-over rates
```python
innings["runs_per_over"] = innings["runs"] / (innings["balls"] / 6)
innings["dot_ball_share"] = 1 - innings["boundary_runs"] / innings["runs"]
```

For bowlers, similar maths reveals economy and wicket percentages.

```python
bowling = pd.DataFrame({
    "bowler": ["Bumrah", "Siraj", "Kuldeep"],
    "overs": [4, 4, 4],
    "runs": [26, 35, 29],
    "wickets": [2, 1, 2],
})

bowling["economy"] = bowling["runs"] / bowling["overs"]
bowling["strike_rate"] = bowling["overs"] * 6 / bowling["wickets"]
```

## Using built-in aggregations
```python
innings["runs"].sum()        # team total
innings["fours"].mean()      # average boundaries per batter
innings.median(numeric_only=True)
```

## Custom operations with `assign`
```python
innings = innings.assign(
    singles=lambda df: df["runs"] - df["boundary_runs"],
    fifty_flag=lambda df: df["runs"] >= 50
)
```

### Tips for smooth operations
- Prefer column-wise operations to loops—they’re the yorkers of pandas: fast and accurate.
- Use `.assign()` to create multiple calculated columns in one readable block.
- Round or format when presenting to coaches; keep raw precision for further analysis.
