# Method Summary: Quick Reference for `.str`

- `str.lower()`, `str.upper()`, `str.title()` – normalise case before comparisons.
- `str.strip()` – remove leading/trailing whitespace from feeds.
- `str.contains()` – boolean filter for keywords (`six`, `review`, `no-ball`).
- `str.extract()` – regex groups for structured columns (bowler, batter, action).
- `str.replace()` – standardise variants ("dot ball" -> "dot").
- `str.split()` – divide commentary into delivery/result parts.
- `str.len()` – check message lengths when crafting social posts.

Chain these methods to transform messy text feeds into clean features the analysts trust.
