# Internet Access: Fetching Live Scores on the Road

Modules such as `urllib.request` and `http.client` let Python pull data from the web—ideal for downloading schedules, live scores, or weather updates mid-tour.

## Quick HTTP request
```python
from urllib.request import urlopen

with urlopen("https://cricketdata.example/live") as response:
    feed = response.read().decode()
print(feed[:80])
```
`urlopen` fetches a live feed, much like the media manager refreshing official updates.

## Handling APIs with `requests` (third-party but popular)
While not in the standard library, many teams use `requests` for cleaner syntax. Knowing the basics helps you switch between standard and external tools with ease.

Staying comfortable with HTTP modules keeps your analysis current wherever the team travels.
