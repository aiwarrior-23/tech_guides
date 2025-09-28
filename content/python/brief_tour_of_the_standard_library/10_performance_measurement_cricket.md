# Performance Measurement: Timing Nets and Simulations

Profiling tools like `timeit` and `cProfile` gauge how fast your Python drills run, just as coaches time sprint sessions.

## Quick benchmarks with `timeit`
```python
import timeit

setup = "from statistics import mean; data = [82, 64, 58, 91]"
duration = timeit.timeit("mean(data)", setup=setup, number=100000)
print(f"Average calculation took {duration:.4f} seconds")
```
`timeit` runs the code repeatedly to provide reliable averages.

## Profiling full programs
```python
import cProfile

cProfile.run("simulate_innings()", sort="tottime")
```
`cProfile` highlights hotspots, showing where optimisations will shave seconds off your pipelines.

Measuring performance ensures reports and simulations stay responsive even when the tournament schedule is tight.
