# Managing Packages with `pip`: Stocking the Team Kit

Inside a virtual environment, `pip` handles installs and upgrades—just like a kit manager ordering the right gear for next week’s tour.

## Installing dependencies
```bash
pip install pandas requests
```
Packages land inside the current environment, leaving other projects untouched.

## Tracking requirements
```bash
pip freeze > requirements.txt
```
`pip freeze` records exact versions so teammates can recreate the kit exactly.

## Installing from requirements
```bash
pip install -r requirements.txt
```
A single command restores the environment on a fresh machine.

Consistent package management keeps every analyst working with the same tools, reducing “it works on my laptop” surprises.
