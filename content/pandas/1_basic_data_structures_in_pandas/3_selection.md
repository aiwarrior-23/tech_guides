# Selection: Picking the Right Batter at the Right Moment

Selection in pandas mirrors selecting players or overs for a replay.

## Column and row basics
```python
# Single column as Series
innings["runs"]

# Multiple columns for a mini score summary
innings[["runs", "balls", "dismissal"]]
```

## Label-based selection with `.loc`
```python
# How did Gill fare?
innings.loc["Gill"]

# Middle-order partnership between Virat and Rahul
innings.loc[["Virat", "Rahul"], ["runs", "balls"]]
```

## Position-based selection with `.iloc`
```python
# First three players, first two stat columns
innings.iloc[:3, :2]
```

## Conditional selection
```python
# Batters who struck at 150+ (runs/balls * 100)
strike_rate = innings["runs"] / innings["balls"] * 100
innings[strike_rate >= 150]
```

### Selection checklist
- Use `.loc` when you think in names (`Gill`, `over 12`).
- Use `.iloc` when you think in positions (first over, top 3 batters).
- Chain conditions with `&` (AND) / `|` (OR) to mirror commentary booth queries: “Show players with 30+ runs *and* 150+ strike rate.”
