# Raising and Handling Multiple Unrelated Exceptions: Covering All Corners

Sometimes different problems can pop up in the same over—like a misfield and a no-ball happening back to back. Python lets you raise or catch multiple independent exceptions cleanly.

## Raising different exceptions based on conditions
```python
def validate_score(runs, wickets):
    if runs < 0:
        raise ValueError("Runs cannot be negative")
    if wickets > 10:
        raise OverflowError("Wickets exceed innings limit")
```
Each check raises a distinct exception so callers know exactly what failed.

## Catching several exceptions together
```python
try:
    update_live_feed()
except (ConnectionError, TimeoutError) as network_issue:
    switch_to_backup_feed()
    print(network_issue)
```
Grouping exceptions keeps the response concise when the fix is the same.

## Handling separately for custom responses
```python
try:
    refresh_pitch_sensors()
except SensorOfflineError:
    alert_ground_staff()
except CalibrationError:
    recalibrate()
```
Different exceptions deserve tailored actions, just like field settings change for each batter.

Clear handling across unrelated exceptions keeps the match control room calm under pressure.
