# Instance Objects: Individual Players in the Squad

Instances are the specific players built from the class blueprint. Each carries its own numbers while sharing team-wide strategies.

## Creating instances
```python
class Player:
    def __init__(self, name, role):
        self.name = name
        self.role = role

smriti = Player("Smriti", "opener")
renuka = Player("Renuka", "seamer")
```
Each instance has unique attribute values despite sharing the same class definition.

## Adding attributes per instance
```python
smriti.runs = 91
renuka.wickets = 3
```
Instances can receive additional attributes as needed, much like individuals collecting personal stats.

This flexibility keeps per-player information tidy while using the shared class playbook.
