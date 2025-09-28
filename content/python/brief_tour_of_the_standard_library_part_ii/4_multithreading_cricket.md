# Multithreading: Splitting Duties in the Control Room

The `threading` module lets your program juggle tasks concurrently—like simultaneously updating score overlays, fetching weather updates, and syncing ball-tracking feeds.

## Launching background threads
```python
import threading

thread = threading.Thread(target=fetch_weather, args=("Mumbai",))
thread.start()
```
Threads run alongside the main program, handling I/O-heavy tasks without locking the score overlay.

## Synchronising with locks
```python
lock = threading.Lock()
with lock:
    update_shared_score()
```
Locks prevent race conditions when multiple threads adjust the same data, similar to coordinators avoiding conflicting announcements.

Multithreading keeps your control room responsive during high-pressure broadcasts.
