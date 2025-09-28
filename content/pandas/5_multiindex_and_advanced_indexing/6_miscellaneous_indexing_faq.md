# FAQ: MultiIndex Tips the Analysts Always Ask

**How do I rename levels?**
```python
balls.index = balls.index.set_names(["phase", "over", "ball"])
```

**How do I flatten the index for exports?**
```python
balls.reset_index()
```

**How do I add a new level?**
```python
balls = balls.assign(match="IND v AUS").set_index("match", append=True).swaplevel(-1, 0)
```

**How do I iterate efficiently?**
Use `for (phase, over), df in balls.groupby(level=["phase", "over"]): ...`

**How do I compare two phases quickly?**
Use `balls.xs("Powerplay 1").compare(balls.xs("Powerplay 2"))` once both phases share shape.

Master these patterns and multi-level scorecards stop feeling intimidating—they become second nature during live analysis.
