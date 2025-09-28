# Standard Modules: Trusted Gear in the Kit Bag

Python ships with a standard library full of ready-made modules—like a kit bag stocked with trusted cricket gear. No extra installs required.

## Timing a spell with `time`
```python
import time

start = time.time()
# simulate a bowling spell
for over in range(4):
    time.sleep(0.1)
end = time.time()
print(f"Spell lasted {end - start:.2f} seconds")
```
`time` helps us measure durations, from over-by-over analysis to tracking how long a simulation takes.

## Random toss calls with `random`
```python
import random

call = random.choice(["heads", "tails"])
print(f"Skipper calls: {call}")
```
`random` supports simulations, toss predictions, or shuffling batting drills.

## Calculating angles with `math`
```python
import math

angle = math.radians(45)
projected_distance = 90 * math.cos(angle)
print(f"Projected boundary distance: {projected_distance:.2f} m")
```
`math` offers trigonometry and more, useful when analysts crunch boundary trajectories.

## Exploring more modules
Other core modules—`statistics`, `pathlib`, `json`, `collections`—cover stats, file paths, data exchange, and specialised containers. They are the durable kit we rely on before reaching for third-party tools.

Knowing the standard library means fewer dependencies and faster prep before match day.
