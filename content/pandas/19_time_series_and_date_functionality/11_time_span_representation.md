# Time Span Representation with `Period`

`Period` objects represent spans like overs, sessions, or tournament weeks.

```python
overs = pd.period_range('2024-03-24 19:30', periods=6, freq='2min')
overs
```

Combine with `.to_timestamp()` when you need precise boundaries for charting.
