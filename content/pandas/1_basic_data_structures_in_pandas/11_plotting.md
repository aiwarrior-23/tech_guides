# Plotting: Quick Visuals for the Broadcast Truck

When the producer asks for a graphic *now*, pandas can ship a basic chart without leaving the notebook. Under the hood it leans on Matplotlib.

```python
import matplotlib.pyplot as plt

innings["runs"].plot(kind="bar", color="#1f77b4", title="Runs by batter")
plt.ylabel("Runs")
plt.tight_layout()
```

## Plotting trends
```python
run_rate_log["run_rate"].plot(figsize=(8, 4), marker="o", title="Runs per over")
plt.axhline(run_rate_log["run_rate"].mean(), color="red", linestyle="--", label="Average")
plt.legend()
plt.tight_layout()
```

## Boundary composition
```python
innings[["fours", "sixes"]].plot(kind="bar", stacked=True, title="Boundary breakdown")
plt.ylabel("Count")
plt.tight_layout()
```

### Handy tips
- Call `plt.tight_layout()` to avoid cut-off labels when you export straight to TV slides.
- Use team colours or sponsor palettes to keep visuals on brand.
- For advanced visuals (wagon wheels, pitch maps), export the cleaned data to specialised plotting libraries, but pandas plots are perfect for sanity-checking numbers.
