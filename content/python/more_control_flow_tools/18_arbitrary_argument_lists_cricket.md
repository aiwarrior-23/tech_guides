# Arbitrary Argument Lists: Coaching a Whole Squad

Sometimes we do not know how many players will show up to the meeting. `*args` and `**kwargs` let a function gather any number of positional or keyword arguments.

## Collecting positional extras with `*args`
```python
def announce_lineup(captain, *batters):
    print(f"Captain: {captain}")
    for batter in batters:
        print(f"- Batter: {batter}")

announce_lineup("Rohit", "Gill", "Kohli", "Rahul")
```
`*batters` becomes a tuple holding every additional name passed in.

## Collecting keyword extras with `**kwargs`
```python
def update_scoreboard(match_id, **stats):
    print(f"Match: {match_id}")
    for key, value in stats.items():
        print(f"{key}: {value}")

update_scoreboard("INDvENG", runs=315, wickets=6, overs=50)
```
`**stats` bundles named arguments into a dictionary, letting us process flexible data sets.

## Combining both
```python
def quick_brief(*players, **notes):
    print("Players present:")
    for player in players:
        print(f"- {player}")
    print("Notes:")
    for topic, detail in notes.items():
        print(f"{topic}: {detail}")

quick_brief("Harman", "Smriti", focus="strike rotation", field="spread")
```
We can receive any mix of names and notes, just like a captain gathering opinions from whoever is around.

Arbitrary argument lists keep our functions flexible even when the squad size or data set changes at the last minute.
