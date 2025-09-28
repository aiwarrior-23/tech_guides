# Error Output Redirection and Program Termination: Managing Press Conferences

`sys.stderr` and `sys.exit` control how errors are reported and when the script ends—akin to directing media questions or cutting a press conference short.

## Writing to stderr
```python
import sys

sys.stderr.write("Warning: DRS feed unstable\n")
```
Use `stderr` for alerts that should stand out from normal output, ensuring analysts notice urgent issues.

## Exiting with status codes
```python
import sys

if not data_loaded:
    sys.exit("Match data missing—halting analysis")
```
Passing a string prints the message and exits with a non-zero status, signalling pipelines that something went wrong.

Controlling error streams keeps automated reports clear, just as team managers manage comms during tense moments.
