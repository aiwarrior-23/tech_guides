# Disallowing Duplicate Labels: Enforcing Unique Scorecards

Pandas 2.0 adds `allow_duplicates=False` to `set_index` so you can fail fast.

```python
clean = pd.DataFrame({"player": ["Gill", "Rahul"], "runs": [72, 33]})
clean.set_index("player", allow_duplicates=False)
```

Alternatively, call `DataFrame.drop_duplicates(subset="player")` before setting the index, or append suffixes to differentiate intentional duplicates (e.g., "Gill (Powerplay)").

When duplicates arise legitimately (home vs away stats), move them into a MultiIndex with match identifiers so each label combination remains unique.
