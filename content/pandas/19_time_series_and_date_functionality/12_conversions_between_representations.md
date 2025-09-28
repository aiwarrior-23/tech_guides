# Converting Between Timestamps, Periods, and Timedeltas

Switch forms to suit the task at hand.

```python
periods = pd.period_range('2024-03-24 19:30', periods=3, freq='6min')
periods.to_timestamp()

timestamps = pd.date_range('2024-03-24 19:30', periods=3, freq='6min')
timestamps.to_period('6min')
```

Use `pd.to_timedelta` for durations (`pd.to_timedelta(['6min', '12min'])`).
