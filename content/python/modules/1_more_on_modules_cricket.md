# More on Modules: Sharing the Team Playbook

Modules are Python files that bundle related functions, stats, and tactics. Think of each module as a coaching manual for a specific part of cricket—bowling drills, batting analysis, pitch reports. Import the manual and you instantly get access to everything inside.

## Importing the playbook
```python
import batting_tips

batting_tips.drill("cover drive")
```
`import` loads the module once and lets us call its functions using dot notation, just like thumbing through a chapter in the coach's binder.

## Renaming on import
```python
import analytics_dashboard as ad

ad.show_partnership_chart()
```
`as` provides a nickname so the module feels natural in fast-paced code reviews—short and sweet when the pressure is on.

## Selective imports
```python
from nutrition_plan import hydrate

hydrate("mid-innings")
```
`from ... import ...` pulls specific tools straight into the namespace. Use it when you only need a couple of plays from a thick manual.

## Reloading when the plan changes
```python
import importlib
import bowling_plan

importlib.reload(bowling_plan)
```
During development, if the coaches tweak the module, `reload()` refreshes it without restarting the whole practice session.

Modules keep our cricket knowledge organised and easy to share across matches, analysts, and training scripts.
