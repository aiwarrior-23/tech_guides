# Differences to R’s `factor`

Pandas categoricals resemble R factors but with helpful twists:
- Missing values use `pd.NA`, not a dedicated level.
- Categories can be added/removed in place without recreating the Series.
- Sorting honours category order by default; R requires `ordered = TRUE` similarly.
- Pandas exposes `categories` as a mutable Index—adjust with `rename_categories` or `reorder_categories`.

Understanding these differences smooths collaboration between Python and R analysts in the same cricket analytics team.
