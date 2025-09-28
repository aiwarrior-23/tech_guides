# Logging: Chronicle Every Over

The `logging` module records events with levels and timestamps, just like an official scorer noting every incident in the match log.

## Basic configuration
```python
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
logging.info("Warm-up complete")
logging.warning("Rain clouds approaching")
```
Each log entry includes the time, severity, and message.

## Separate loggers for subsystems
```python
ball_tracker_log = logging.getLogger("ball_tracker")
ball_tracker_log.error("Camera feed lost")
```
Custom loggers keep messages organised by department.

Good logging makes post-match review straightforward and helps debug issues faster.
