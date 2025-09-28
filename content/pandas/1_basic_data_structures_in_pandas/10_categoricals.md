# Categoricals: Locking in Batting Orders and Venues

Many cricket attributes come from a fixed list—batting positions, venues, wicket types. pandas categoricals enforce that list, enabling faster comparisons and consistent sorting.

```python
positions = pd.Categorical(
    ["opener", "opener", "number 3", "finisher", "all-rounder"],
    categories=["opener", "number 3", "middle", "finisher", "all-rounder"],
    ordered=True
)

full_card["position"] = positions
full_card.sort_values("position")[["player", "position", "runs"]]
```

Categoricals save memory and make sorting by innings order natural.

## Converting an existing column
```python
full_card["dismissal"] = full_card["dismissal"].astype("category")
full_card["dismissal"].cat.categories
```

## Renaming categories
```python
full_card["dismissal"] = full_card["dismissal"].cat.rename_categories(lambda x: x.replace("†", "caught by "))
```

### Why analysts like categoricals
- They prevent typos—`"Opener"` vs `"opener"` stands out immediately.
- Ordered categories power comparisons (e.g., `cat.codes`) for batting position-based charts.
- Memory savings matter when you have thousands of domestic players across seasons.
