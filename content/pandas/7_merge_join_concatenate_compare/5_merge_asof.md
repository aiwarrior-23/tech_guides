# `merge_asof()`: Matching Nearest Events (DRS, Bowling Speeds)

`merge_asof` pairs each row with the closest key on or before it—ideal for attaching the latest bowling speed reading to each delivery.

```python
speeds = pd.DataFrame({"timestamp": [1.0, 1.8, 2.5, 3.1], "speed": [141, 143, 139, 140]})
deliveries = pd.DataFrame({"timestamp": [1.2, 2.0, 2.9, 3.4], "ball": [1, 2, 3, 4]})
matched = pd.merge_asof(deliveries, speeds, on="timestamp")
matched
```

Specify `direction="nearest"` or `"forward"/"backward"` depending on whether you want the closest reading or only prior readings.

Add `by` to perform within groups (e.g., per bowler).
