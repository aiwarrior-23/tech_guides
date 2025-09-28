# Generating Timestamp Ranges

`date_range` produces evenly spaced intervals—handy for simulating overs or scheduling practice sessions.

```python
slot_times = pd.date_range('2024-03-24 10:00', periods=6, freq='30min')
slot_times
```

Use `freq='B'` for business days when planning training across weeks.
