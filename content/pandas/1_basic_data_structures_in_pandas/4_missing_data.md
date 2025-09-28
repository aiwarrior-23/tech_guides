# Missing Data: Filling Gaps After a Rain Break

Matches rarely hand you perfect data. A lost ball-tracking frame or a scorer’s lapse introduces holes. pandas marks these with `NaN` (
Not a Number).

```python
bench = pd.DataFrame({
    "player": ["Axar", "DK", "Shardul"],
    "role": ["all-rounder", None, "seamer"],
    "powerplay_runs": [12, 18, None],
})
bench
```

## Detecting gaps
```python
bench.isna()
bench.isna().sum()  # count missing entries per column
```

## Filling in sensible defaults
```python
bench["role"].fillna("finisher", inplace=True)
bench["powerplay_runs"].fillna(0, inplace=True)
```

## Dropping rows that lack key intel
```python
clean_bench = bench.dropna(subset=["powerplay_runs"])
```

Use different strategies:

- *Forward fill (`ffill`)*: carry the last known value (e.g., rain delayed DLS par score).
- *Backward fill (`bfill`)*: borrow the next known value.

```python
rain_break = pd.Series([45, None, None, 63], name="score")
rain_break.ffill()
```

### Golden rules
- Decide whether missing data means “0”, “unknown”, or “needs attention”.
- Document fill strategies in reports—coaches love transparency when numbers shift.
- Use `dropna` sparingly; if you throw away overs, your run-rate analysis may mislead the captain.
