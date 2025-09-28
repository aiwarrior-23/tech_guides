# Gotchas: Staying Out of Trouble

- **Concatenating mismatched categoricals** auto-union the categories, potentially reordering them. Recast afterwards.
- **`groupby` on unordered categoricals** may use category order—set `observed=True` to skip unused levels.
- **`value_counts()`** defaults to sorting by frequency; use `sort=False` to keep category order.
- **`astype("category")`** without specifying categories picks alphanumeric order; set `CategoricalDtype` explicitly if batting order matters.
