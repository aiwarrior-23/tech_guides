# JSON: Streaming Ball-by-Ball Feeds

Third-party providers ship live data as JSON. pandas can read nested structures and flatten them for analysis.

```python
import json
from pandas import json_normalize

json_payload = {
    "match": "IND-AUS 1st ODI",
    "innings": [
        {"over": 1, "ball": 1, "bowler": "Starc", "batter": "Rohit", "runs": 4},
        {"over": 1, "ball": 2, "bowler": "Starc", "batter": "Rohit", "runs": 0},
        {"over": 1, "ball": 3, "bowler": "Starc", "batter": "Rohit", "runs": 1},
    ]
}

balls = json_normalize(json_payload, record_path="innings")
balls.head()
```

## Loading from a file or API response
```python
with open("feeds/ind_aus_live.json", "r", encoding="utf-8") as f:
    feed = json.load(f)
score = json_normalize(feed, record_path="deliveries")
```

## Handling nested data
Use `record_path` for arrays and `meta` to keep top-level info like venue.

```python
json_normalize(
    feed,
    record_path="deliveries",
    meta=["venue", "match_date"],
    record_prefix="delivery_"
)
```

### When exporting
```python
full_card.to_json("exports/innings.json", orient="records", force_ascii=False)
```

### Checklist
- Inspect keys with `feed.keys()` before normalising to avoid missing nested sections.
- Use `orient="records"` for row-wise JSON—easiest for front-end dashboards.
- Always note the provider’s schema version; a sudden rename from `"batsman"` to `"batter"` can break scripts mid-series.
