# Comparing Sequences: Stats Face-Offs Made Simple

Sometimes we need to know if two scorecards match or if one innings outshines another. Comparing sequences tells us exactly how they line up.

## Straight comparison
```python
predicted = [1, 0, 2, 4, 1, 0]
actual = [1, 0, 2, 4, 1, 0]
print(predicted == actual)
```
The lists match ball for ball, so Python confirms the analyst called it perfectly.

## Finding the first difference
```python
for ball, (p, a) in enumerate(zip(predicted, actual), start=1):
    if p != a:
        print(f"Mismatch on ball {ball}: predicted {p}, got {a}")
        break
else:
    print("Every ball matched the prediction")
```
By walking both lists together we catch the exact moment the game surprised us.

## Comparing totals, not order
```python
player_a = [4, 1, 2, 0, 6]
player_b = [6, 0, 4, 1, 2]
print(sum(player_a) == sum(player_b))
```
Even when the strokes came in a different order, totals tell us if they scored the same overall.

## Tuple comparisons follow natural ordering
```python
best_partnership = (120, "Gill & Kohli")
other_partnership = (95, "Rohit & Rahul")
print(best_partnership > other_partnership)
```
Python compares the first element (runs) before even glancing at the names, so we instantly learn which partnership stood taller.

Sequence comparisons help us double-check predictions, spot turning points, and celebrate the combinations that mattered most.
