# CSV & Text Files: Trading Scorecards Across Venues

Comma-separated values remain the lingua franca of cricket analysts. Here’s how to ingest the scoreboard the moment the stadium scorer emails it across.

## Reading CSV
```python
import pandas as pd
from io import StringIO

csv_data = StringIO(
"""player,runs,balls,fours,sixes,dismissal\nGill,72,45,8,2,c Carey b Zampa\nRohit,41,32,5,2,b Zampa\nVirat,18,21,2,0,lbw Starc\nRahul,33,28,3,1,not out\nHardik,27,18,2,1,b Hazlewood\n"""
)
innings = pd.read_csv(csv_data)
innings.head()
```

## Control delimiters and headers
```python
psv_data = StringIO(
"player|overs|maidens|runs|wickets\nBumrah|4|0|26|2\nSiraj|4|0|35|1\n"
)
bowling = pd.read_csv(psv_data, sep="|")
```

## Parsing dates in text feeds
```python
log_data = StringIO(
"date,opponent,venue,result\n24-03-2024,Australia,Mumbai,Won\n27-03-2024,Australia,Delhi,Lost\n"
)
schedule = pd.read_csv(log_data, dayfirst=True, parse_dates=["date"])
```

## Writing back to CSV
```python
innings.to_csv("exports/ind_vs_aus_innings.csv", index=False)
```

### Field notes
- Keep encoding in mind (`encoding="utf-8"`) when dealing with player names containing accents.
- Replace placeholders like `"DNB"` with `NaN` during read using `na_values=["DNB"]`.
- Set `dtype` for key columns (like `overs` as `float32`) before heavy calculations to save memory.
