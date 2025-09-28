# Other Useful GroupBy Features

- `observed=True` speeds up grouped calculations on categoricals while ignoring unused levels.
- `dropna=False` keeps groups for missing keys when you want to report gaps.
- Combine `groupby` with `plot`:
```python
batting.groupby("role")["runs"].sum().plot.bar(title="Runs by role")
plt.tight_layout()
```
- Use `groupby().ngroup()` to assign numeric ids per group for scheduling practice drills.
