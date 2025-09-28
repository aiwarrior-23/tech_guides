# DateOffset Objects: Scheduling Adjustments

Offsets shift timestamps by cricket-friendly increments.

```python
from pandas.tseries.offsets import Day, Hour

next_day_training = pd.Timestamp('2024-03-24 10:00') + Day(1)
lights_on = pd.Timestamp('2024-03-24 18:00') + Hour(1)
```

Custom offsets like `pd.offsets.MonthBegin()` help when planning franchise leagues across months.
