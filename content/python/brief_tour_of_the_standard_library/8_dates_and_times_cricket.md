# Dates and Times: Scheduling Tours and Sessions

The `datetime` module handles fixtures, travel itineraries, and practice slots—your off-field scheduler.

## Current timestamp
```python
from datetime import datetime

now = datetime.now()
print(now.strftime("%d %b %Y, %H:%M"))
```
Format codes produce watch-friendly strings for staff bulletins.

## Calculating durations
```python
from datetime import timedelta

match_start = datetime(2024, 5, 12, 19, 30)
innings_break = match_start + timedelta(minutes=90)
print("Innings break at", innings_break.time())
```
`timedelta` adds or subtracts time, helping plan nets between fixtures.

## Time zones with `zoneinfo`
```python
from zoneinfo import ZoneInfo

start = datetime(2024, 5, 12, 19, 30, tzinfo=ZoneInfo("Asia/Kolkata"))
print(start.astimezone(ZoneInfo("Australia/Sydney")))
```
`zoneinfo` converts times across venues, ensuring logistics stay consistent.

Date and time tools keep the squad punctual from tour to tour.
