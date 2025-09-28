# `merge_ordered()`: Aligning Sorted Series (e.g., Net Run Rate vs Time)

When you track metrics over time, `merge_ordered` keeps sequence intact while filling missing values.

```python
nrr = pd.DataFrame({"over": [5, 10, 15, 20], "nrr": [7.8, 6.5, 6.9, 7.4]})
wickets = pd.DataFrame({"over": [4, 7, 13, 18], "total_wkts": [0, 1, 2, 3]})
ordered = pd.merge_ordered(nrr, wickets, on="over")
ordered
```

Forward-fill the wicket count to keep context between wicket events:
```python
pd.merge_ordered(nrr, wickets, on="over", fill_method="ffill")
```

Great for overlaying separate feeds (run-rate and wicket fall) on the same timeline.
