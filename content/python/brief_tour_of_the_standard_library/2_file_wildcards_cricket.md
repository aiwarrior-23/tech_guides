# File Wildcards: Selecting Match Clips in Bulk

The `glob` module uses patterns to find files, similar to an analyst pulling all powerplay clips without naming each one.

## Basic glob pattern
```python
from glob import glob

powerplay_clips = glob("highlights/powerplay_*.mp4")
print(powerplay_clips)
```
`*` matches any characters, grabbing every file that shares the prefix.

## Recursive search
```python
from glob import glob

all_scorecards = glob("season/**/scorecard_*.json", recursive=True)
```
`**` traverses subdirectories, letting you gather data from multiple tournaments in one sweep.

Wildcards save hours when you batch-process match assets.
