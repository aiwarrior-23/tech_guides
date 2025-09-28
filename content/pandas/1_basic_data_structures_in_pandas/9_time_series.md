# Time Series: Tracking Momentum Over Overs

Cricket is a timeline: overs, sessions, days. pandas makes it easy to attach timestamps so you can study tempo shifts.

```python
import numpy as np

run_rate_log = pd.DataFrame({
    "over": range(1, 21),
    "runs": [6, 8, 5, 7, 10, 9, 4, 12, 6, 7, 5, 9, 11, 8, 6, 10, 7, 9, 13, 8]
})

run_rate_log["time"] = pd.date_range("2024-03-24 19:30", periods=len(run_rate_log), freq="6min")
run_rate_log = run_rate_log.set_index("time")
run_rate_log
```

## Rolling averages to smooth tempo
```python
run_rate_log["run_rate"] = run_rate_log["runs"]
run_rate_log["rolling_rr"] = run_rate_log["run_rate"].rolling(window=3, min_periods=1).mean()
run_rate_log[["run_rate", "rolling_rr"]].head()
```

## Resampling to overs or sessions
```python
# Every 30 minutes (5 overs) average runs
run_rate_log["runs"].resample("30min").sum()
```

## Handling time-zone shifts
```python
run_rate_log.tz_localize("Asia/Kolkata").tz_convert("Europe/London").head(2)
```

### Time series game plan
- When logging ball-by-ball feeds, convert to datetime immediately to avoid downstream headaches.
- Use rolling windows to smooth noisy data—great for TV graphics showing run-rate surge.
- Resample to sessions (before/after drinks) to compare momentum swings.
