# Timestamp Limitations

Pandas timestamps use nanosecond precision within the range `1677-09-21` to `2262-04-11`. Historical matches before that require `object` or `Period` types.

Large timezone datasets may trigger `OutOfBoundsDatetime`. Catch and handle gracefully:
```python
try:
    pd.Timestamp('1500-01-01')
except pd.errors.OutOfBoundsDatetime as err:
    print(err)
```
