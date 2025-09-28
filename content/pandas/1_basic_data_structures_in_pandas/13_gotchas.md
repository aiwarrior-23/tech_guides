# Gotchas: Avoiding Run-Outs in pandas

Even seasoned analysts trip over a few pandas quirks. Keep these in mind so your pipelines stay match-ready.

## Copy vs view confusion
```python
subset = innings[["runs", "balls"]]
subset["strike_rate"] = subset["runs"] / subset["balls"] * 100  # SettingWithCopyWarning!
```

> Fix: use `.copy()` before editing.
```python
subset = innings[["runs", "balls"]].copy()
subset["strike_rate"] = subset["runs"] / subset["balls"] * 100
```

## Mixed data types after import
CSV files sometimes mix numbers and text (`"--"` for did-not-bat). Explicitly convert or coerce.
```python
innings["runs"] = pd.to_numeric(innings["runs"], errors="coerce")
```

## Index misalignment during arithmetic
When adding Series with different indexes, pandas aligns labels rather than positions.
```python
powerplay = innings.loc["Gill":"Virat", "runs"]
finisher = innings.loc["Rahul":, "runs"]
(powerplay + finisher).fillna(0)
```
Ensuring consistent indexes (or resetting them) prevents accidental `NaN` totals.

## Date parsing surprises
Stadium feeds often use day-first dates (`"24-03-2024"`).
```python
pd.read_csv("feed.csv", dayfirst=True, parse_dates=["start_time"])
```

## Large integer IDs turning into floats
Scorecard IDs beyond 2^53 lose precision in JavaScript contexts; store them as strings or pandas `Int64` dtype.

### Guiding principle
Treat pandas like the third umpire: double-check decisions, keep logs of transformations, and you’ll rarely be sent upstairs for review.
