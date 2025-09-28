# `crosstab()`: Frequency Tables for Quick Briefings

`pd.crosstab` produces contingency tables—ideal for summarising dismissal types or scoring zones.

```python
dismissals = pd.DataFrame({
    "bowler": ["Zampa", "Zampa", "Starc", "Hazlewood"],
    "dismissal": ["catch", "bowled", "lbw", "bowled"]
})

pd.crosstab(dismissals["bowler"], dismissals["dismissal"], normalize="index")
```

Normalise per row or overall to present percentages to commentators.
