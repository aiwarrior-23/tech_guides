# A Word About Names and Objects: Player Jerseys and Roles

In Python, names are like player jerseys and objects are the players themselves. A jersey can be reassigned to another player, but the individual retains their own stats.

## Binding a name to an object
```python
opener = {"name": "Gill", "runs": 91}
```
Here, `opener` points to a dictionary object containing Gill’s numbers. Reassigning `opener` later does not change the original record.

## Multiple names, same object
```python
vice_captain = opener
vice_captain["runs"] = 95
print(opener["runs"])  # 95
```
Both names point to the same dictionary, so updating through one alias affects the shared stats—just like two analysts referencing the same player sheet.

Grasping the difference between names and objects prevents mix-ups when passing data around team meetings.
