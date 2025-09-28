# Dictionaries: The Scoreboard Cabinet

Dictionaries pair labels with values, just like a scoreboard that matches a player's name with their runs, strike rate, or wickets. Think of them as cabinets where each drawer has a name and stores a stat.

## Building the batting card
```python
player_stats = {
    "Harmanpreet": {"runs": 68, "balls": 45},
    "Deepti": {"runs": 32, "balls": 28},
}
print(player_stats["Harmanpreet"]["runs"])
```
Each key is a player, and the value is another dictionary holding their numbers. Square brackets fetch the exact drawer we want.

## Adding and updating entries
```python
player_stats["Deepti"]["runs"] += 4          # bump after a boundary
player_stats["Sneh"] = {"runs": 12, "balls": 8}
player_stats.update({"Jemimah": {"runs": 26, "balls": 20}})
player_stats |= {"Harleen": {"runs": 18, "balls": 14}}  # merge using |
print(player_stats)
```
Assignment and `update()` let us slot in new drawers or refresh the numbers. The merge operator `|` (Python 3.9+) blends another card right into place.

## Safely reading data
```python
strike_rate = player_stats.get("Jemimah", {}).get("runs", 0)
print(strike_rate)
needed = player_stats.setdefault("Pooja", {"runs": 0, "balls": 0})
print(needed)
```
`get()` politely asks for a value and returns a fallback if the name is missing. `setdefault()` both reads and, when absent, creates a default drawer in one move.

## Removing entries when the match is over
```python
benched = player_stats.pop("Harleen", None)   # remove by key with fallback
print(benched)
last_added = player_stats.popitem()           # remove the most recent entry
print(last_added)
del player_stats["Sneh"]
print(player_stats)
```
`pop()` returns the removed record, `popitem()` peels off the newest addition (dictionaries preserve insertion order), and `del` quickly empties a named drawer.

## Exploring the cabinet views
```python
print(player_stats.keys())     # player names view
print(player_stats.values())   # list-like view of the stats
print(player_stats.items())    # pairs of name and stat bundle
```
These live views update automatically as the dictionary changes—no need to recalculate snapshots by hand.

## Looping through the cabinet
```python
for name, stats in player_stats.items():
    runs = stats.get("runs", 0)
    balls = stats.get("balls", 0)
    print(f"{name}: {runs} runs off {balls} balls")
```
`items()` hands us both the key and the value so we can read the full story in a single pass.

## Dictionary comprehensions for quick tallies
```python
balls = {
    "Over 1": [1, 0, 4, 1, 0, 2],
    "Over 2": [6, 1, 1, 0, 2, 4],
}
over_totals = {over: sum(deliveries) for over, deliveries in balls.items()}
print(over_totals)
```
With a comprehension we transform raw deliveries into an instant over-by-over summary.

## Converting other data into a dict
```python
partnership_pairs = [("Gill & Virat", 120), ("Rohit & Rahul", 95)]
partnership_dict = dict(partnership_pairs)
print(partnership_dict)
```
`dict()` turns a list of pairs into a labelled cabinet. Any iterable of two-item tuples does the trick.

## Copying and clearing the scoreboard
```python
copy_stats = player_stats.copy()
player_stats.clear()
print(player_stats)
print(copy_stats)
```
`copy()` provides a fresh cabinet so future tweaks do not spill into the original, and `clear()` empties everything when we move on to the next match.

Dictionaries keep our cricket data labelled, adjustable, and ready for quick lookups—making the scorer's table feel super organised.
