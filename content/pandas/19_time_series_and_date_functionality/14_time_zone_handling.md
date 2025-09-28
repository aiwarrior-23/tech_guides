# Time Zone Handling: Home vs Away Schedules

Localise to stadium time, then convert for travelling analysts.

```python
ts = pd.Timestamp('2024-03-24 19:30').tz_localize('Asia/Kolkata')
ts_aus = ts.tz_convert('Australia/Sydney')
ts_aus
```

When logging events, store timezone-aware timestamps to avoid confusion during day-night matches.

Use `tz_localize(None)` when stripping timezone information for aggregation.
