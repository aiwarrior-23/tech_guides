# Defining Clean-up Actions: Packing Up After Practice

`finally` blocks and context managers make sure equipment is packed up even when practice ends abruptly.

## Using `try`/`finally`
```python
kit_room = open("gear.txt", "w", encoding="utf-8")
try:
    kit_room.write("Helmets cleaned\n")
finally:
    kit_room.close()
```
`finally` executes no matter what happened in the `try` block, guaranteeing the file closes.

## Combining with `except`
```python
try:
    review_decision()
except ThirdUmpireOffline:
    switch_to_manual_process()
finally:
    log_review_time()
```
Even if an exception occurs, `finally` logs the total time taken.

## Prefer context managers
```python
with open("gear.txt", "w", encoding="utf-8") as kit_room:
    kit_room.write("Nets packed away\n")
```
`with` wraps the setup and clean-up for you, keeping the dressing room tidy without extra code.

Clean-up actions ensure your program leaves no loose ends when the innings ends unexpectedly.
