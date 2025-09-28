# Representing Out-of-Bounds Spans

For matches outside pandas’ timestamp range (e.g., historical Tests), fall back to `Period` or `object` dtypes.

```python
historic = pd.Series(['ENG v AUS'], index=pd.PeriodIndex(['1882-08'], freq='M'))
```

Store the original string alongside structured metadata to avoid losing precision.
