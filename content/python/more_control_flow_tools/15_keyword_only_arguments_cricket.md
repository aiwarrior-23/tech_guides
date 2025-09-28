# Keyword-Only Arguments: Call Out the Play

Keyword-only parameters require callers to label each value—perfect when we never want to mix up who is doing what.

## Using `*` to mark keyword-only slots
```python
def bowling_plan(format, *, powerplay_overs, death_overs):
    print(f"Format: {format}, Powerplay overs: {powerplay_overs}, Death overs: {death_overs}")

bowling_plan("T20", powerplay_overs=3, death_overs=2)
```
Everything after `*` must be provided with a keyword. The format stays positional, but the overs must be named to avoid confusion.

## Combining with defaults
```python
def review_strategy(*, reviews=2, timer=15):
    print(f"Reviews left: {reviews}, Decision timer: {timer} seconds")

review_strategy()
review_strategy(timer=10)
```
Default values still work, while keywords keep the plan readable.

Keyword-only arguments are like calling field placements by name over the walkie-talkie—nobody mistakes "cow corner" for "deep midwicket."
