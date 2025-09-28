# Plotting Backends: Switching to Plotly, Altair, hvPlot

Pandas can route plots to interactive backends by setting an option.

```python
pd.options.plotting.backend = "plotly"
interactive = batting.set_index("player")["runs"].plot(kind="bar", title="Runs vs AUS")
interactive.show()
```

Popular choices:
- **Plotly** – interactive web graphics for analysts.
- **hvPlot** – quick dashboards with Bokeh under the hood.
- **Altair** – declarative charts when combining with Vega-Lite.

Switch back with `pd.options.plotting.backend = "matplotlib"` when exporting static PDFs.
