# Importing and Exporting Data: Moving Scorecards Between Camps

Analysts constantly swap data—CSV from the stadium scorer, Excel from the batting coach, JSON from a third-party feed. pandas makes the hand-offs painless.

## Reading scorecards
```python
innings = pd.read_csv("data/ind_vs_aus_odi.csv")
bench = pd.read_excel("data/bench_strength.xlsx", sheet_name="Mumbai")
ball_feed = pd.read_json("data/ball_by_ball.json")
```

Include options to interpret dates or specify headers.

```python
ball_feed = pd.read_csv(
    "data/ball_by_ball.csv",
    parse_dates=["timestamp"],
    dtype={"over": "int16", "ball": "int8"}
)
```

## Saving curated outputs
```python
full_card.to_csv("exports/final_card.csv", index=False)
over_summary.to_excel("exports/over_summary.xlsx", index=False)
coach_notes.to_json("exports/coach_notes.json", orient="records", indent=2)
```

### Best practices
- Keep a `data/` folder for raw feeds and an `exports/` folder for cleaned results so teammates know which files they can trust.
- Use `index=False` when exporting unless the index carries crucial info (like player names).
- Document conversions (e.g., `dtype` changes) in a README; when the analyst on the next tour reruns your notebook, they will thank you.
