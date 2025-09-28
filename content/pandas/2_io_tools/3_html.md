# HTML: Scraping Score Tables from Live Blogs

When an official scoreboard only lives on the web, `read_html` can extract tables straight into pandas.

```python
html_table = """
<table>
  <tr><th>Player</th><th>Runs</th><th>Balls</th></tr>
  <tr><td>Gill</td><td>72</td><td>45</td></tr>
  <tr><td>Rohit</td><td>41</td><td>32</td></tr>
</table>
"""

score_tables = pd.read_html(html_table)
score_tables[0]
```

Existing URLs work the same way:

```python
score_tables = pd.read_html("https://example.com/match/scorecard")
batting_card = score_tables[0]
```

## Cleaning up scraped tables
- Rename headers to consistent names (`.rename(columns={...})`).
- Drop irrelevant rows (like “Extras” or “Total”) using boolean masks.
- Convert string columns to numeric with `pd.to_numeric`.

```python
batting_card = batting_card.rename(columns=str.lower)
batting_card["runs"] = pd.to_numeric(batting_card["runs"], errors="coerce")
```

### HTML exporting
```python
partnership_table.to_html("exports/partnership.html", index=False)
```

### Precautions
- Websites may change structure mid-series; wrap scrapers in `try/except` and log failures.
- Respect robots.txt and provider terms—scraping official league sites without permission can result in blocked access.
