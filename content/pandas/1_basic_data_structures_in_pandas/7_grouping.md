# Grouping: Insights from Dressing-Room Huddles

`groupby` lets you split a DataFrame into logical chunks, run calculations, and stitch the results back—like coaches reviewing openers vs middle-order vs finishers.

```python
# Add batting position for grouping
full_card = full_card.assign(
    batting_group=lambda df: df["role"].replace({
        "opener": "Powerplay",
        "number 3": "Powerplay",
        "finisher": "Death",
        "all-rounder": "Middle"
    })
)

full_card.groupby("batting_group")["runs"].sum()
```

## Multiple aggregations at once
```python
full_card.groupby("batting_group").agg(
    total_runs=("runs", "sum"),
    average_strike_rate=("strike_rate", "mean"),
    max_sixes=("sixes", "max")
).round(1)
```

## Grouping over multiple keys
Analyse performance per role and dismissal type.

```python
full_card.groupby(["batting_group", "dismissal"]).size()
```

## Iterating through groups
```python
for group, data in full_card.groupby("batting_group"):
    print(f"\n=== {group} ===")
    print(data[["player", "runs", "balls"]])
```

### Grouping tips
- Keep group labels short and meaningful; they become index levels in the result.
- Use named aggregations (tuples `(column, func)`) for readable output.
- After heavy `groupby`, consider `.reset_index()` to flatten the result for charts or exports.
