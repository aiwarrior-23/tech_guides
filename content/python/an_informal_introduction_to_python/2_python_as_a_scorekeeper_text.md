# Python as a Scorekeeper: Talking Cricket with Text

Score sheets are not just about numbers; they also hold player names, mini notes, and crowd chants. Python can tidy up all that text for us so the story of the match is clear.

## Introducing the players (string basics)
```python
opener = "Smriti Mandhana"
non_striker = "Shafali Verma"
pairing = opener + " & " + non_striker
print(pairing)
```
Strings are pieces of text. Using `+` joins the names exactly like writing them together on a lineup card.

## Shouting the big moments (f-strings)
```python
runs = 6
batter = "Rinku Singh"
print(f"{batter} smashes {runs} runs! Crowd goes wild!")
```
An f-string lets us drop numbers and names straight into a sentence. It reads like a live commentator updating the crowd.

## Keeping the scoreboard tidy (string methods)
```python
raw_entry = "  harmanpreet kaur  hits a four!  "
neat_entry = raw_entry.strip().title()
print(neat_entry)
```
Methods such as `.strip()` remove extra spaces, and `.title()` capitalises each word. It is the digital version of erasing a messy scribble and rewriting it neatly.

## Splitting the over summary
```python
summary = "1, 0, 4, W, 2, 1"
balls = summary.split(", ")
print(balls)
```
`.split()` turns a single string into a list of ball-by-ball notes. Now each delivery is easy to inspect, just like scanning the dots and boundaries column on paper.

## Why this matters
Being comfortable with strings helps Python explain the match in plain words. Once you can clean names, format commentary, and break down over summaries, you are ready to pair text with the numerical insights from our scorekeeper.
