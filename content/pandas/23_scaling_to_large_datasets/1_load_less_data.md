# Load Less Data

- Select only needed columns with `usecols`.
- Filter rows at read-time using `nrows`, `skiprows`, or predicates in database queries.

```python
pd.read_csv('ipl_ball_by_ball.csv', usecols=['match_id', 'over', 'ball', 'runs_off_bat'], dtype={'match_id': 'int32'})
```

For historical archives, pre-filter in SQL before pulling into pandas.
