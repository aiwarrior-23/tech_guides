# Saving Structured Data with `json`: Sharing Match Insights

JSON files are like digital scorecards you can email to analysts worldwide. Python’s `json` module converts dictionaries and lists into this portable format.

## Exporting match stats
```python
import json

score = {
    "match": "IND vs AUS",
    "venue": "Mumbai",
    "result": "India win by 6 wickets",
    "top_scorers": [
        {"name": "Gill", "runs": 94},
        {"name": "Rahul", "runs": 58},
    ],
}

with open("match.json", "w", encoding="utf-8") as fp:
    json.dump(score, fp, indent=2)
```
`json.dump` writes structured data in a human-readable way thanks to `indent=2`.

## Loading it back in
```python
with open("match.json", "r", encoding="utf-8") as fp:
    loaded = json.load(fp)
print(loaded["top_scorers"][0]["name"])
```
`json.load` converts the file back into Python objects so you can run fresh analysis.

## Converting strings
```python
payload = json.dumps(score)
print(payload)
```
`json.dumps` returns a string—ideal for broadcasting stats over an API or storing in a database column.

Using JSON keeps your cricket data consistent with the formats analysts and dashboards already expect.
