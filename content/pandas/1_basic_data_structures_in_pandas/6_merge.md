# Merge: Combining Feeds Like a Broadcast Truck

Live matches pull data from scorers, Hawkeye, and analyst notes. `merge` stitches these feeds into one trusted scorebook.

```python
player_roles = pd.DataFrame({
    "player": ["Gill", "Rohit", "Virat", "Rahul", "Hardik"],
    "role": ["opener", "opener", "number 3", "finisher", "all-rounder"],
})

innings_reset = innings.reset_index().rename(columns={"index": "player"})
full_card = innings_reset.merge(player_roles, on="player", how="left")
full_card
```

## Merging on multiple keys
Imagine ball-tracking data keyed by over and ball.

```python
ball_summary = score_by_ball.merge(
    player_roles,
    left_on="batter",
    right_on="player",
    how="left"
)
```

## Choosing the right merge type
- `inner` – keep overlapping rows only (like intersecting official scorers with analytics feed).
- `left` – keep everything from the first table (primary scorecard) and bring extras when available.
- `outer` – keep all rows from both tables; fills missing sections with `NaN`.

```python
coach_notes = pd.DataFrame({
    "player": ["Gill", "Iyer", "Axar"],
    "note": ["needs more singles", "work on strike rotation", "great in nets"]
})

innings_reset.merge(coach_notes, on="player", how="outer")
```

### Merge checklist
- Always inspect key columns for duplicates or typos before merging—“Hardik” vs “Hardik Pandya” breaks joins.
- After merging, use `.isna()` on important columns like `role` to confirm everyone matched correctly.
- Keep intermediate tables (like `innings_reset`) so you can merge multiple data sources without retyping column renames.
