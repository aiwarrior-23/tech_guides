# Enriching Exceptions with Notes: Adding Context to the Match Report

Python 3.11 introduced `Exception.add_note()`, letting you attach extra details—like scribbling a quick explanation on the back of a scorecard.

## Adding a note before raising
```python
try:
    analyze_weather_feed()
except WeatherFeedError as error:
    error.add_note("Source: stadium-weather-south")
    error.add_note("Fallback: switch to manual readings")
    raise
```
Each note provides more context without altering the original message.

## Notes in the traceback
```
WeatherFeedError: feed timeout

Note: Source: stadium-weather-south
Note: Fallback: switch to manual readings
```
The traceback now includes the notes, helping on-call analysts respond faster.

Attaching notes keeps exception reports as informative as the captain’s briefing on match morning.
