# Viewing Data: Glancing at the Scoreboard

Once the sheet is ready, take a quick glance—just like the analyst checking the dressing-room TV to confirm the numbers.

```python
innings.head()      # first five batters
innings.tail(2)     # last two entries (usually finishers)
```

Use `info()` to ensure every column landed with the right data type.

```python
innings.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Index: 6 entries, Gill to Hardik
Data columns (total 5 columns):
 #   Column     Non-Null Count  Dtype 
---  ------     --------------  ----- 
 0   runs       6 non-null      int64 
 1   balls      6 non-null      int64 
 2   fours      6 non-null      int64 
 3   sixes      6 non-null      int64 
 4   dismissal  6 non-null      object
```

Summaries like `describe()` hand you the broadcasters’ favourite numbers in seconds.

```python
innings.describe()
```

Need a quick look at a specific slice? Use `sample()` or `head(n)` with larger values.

```python
innings.sample(3, random_state=7)
```

### Why it matters

- Catch missing dismissals or ball counts before you calculate strike rates.
- Confirm data types: strike-rate math fails if `runs` arrived as strings.
- Keep `info()` output in post-match logs so teammates know how clean the feed was when you ran the analysis.
