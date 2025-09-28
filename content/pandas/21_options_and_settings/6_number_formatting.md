# Number Formatting

Control scientific notation and thousands separators.

```python
pd.set_option('display.float_format', '{:,.2f}'.format)
```

Reset with `pd.reset_option('display.float_format')` when switching contexts (e.g., from financials back to raw strike rates).
