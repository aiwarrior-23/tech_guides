# Executing Modules as Scripts: Match-Day Briefings

Sometimes a module needs to run a short briefing when launched directly, but stay quiet when imported into other code. Python gives us the `if __name__ == "__main__"` guard for exactly that.

## Writing the guard
```python
# file: toss_brief.py

def print_brief(opponent):
    print(f"Win the toss? Choose to bat against {opponent}.")

if __name__ == "__main__":
    print("Running toss briefing...")
    print_brief("Australia")
```
When we execute `python toss_brief.py`, the message prints. If another module imports `toss_brief`, only the functions load—no surprise announcements over the dressing-room speakers.

## Triggering the script from the terminal
```bash
python toss_brief.py
```
The guard ensures this `main` branch is the exclusive territory for match-day briefings.

## Reusing the module elsewhere
```python
from toss_brief import print_brief

print_brief("England")
```
Imported code skips the guarded block, so the module behaves like a calm reference guide after the initial pep talk.

This pattern keeps modules versatile: lively when run as scripts, disciplined when part of a larger program.
