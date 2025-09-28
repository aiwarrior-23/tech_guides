# Quality Control: Keeping Stats Trustworthy

Modules like `unittest` and `doctest` act as training drills for your code, verifying that analytics stay accurate before match day.

## Unit testing basics
```python
import unittest

class RunRateTests(unittest.TestCase):
    def test_rate(self):
        self.assertAlmostEqual(run_rate(120, 20), 6.0)

if __name__ == "__main__":
    unittest.main()
```
`unittest` structures tests into suites, similar to scheduled practice sessions.

## Docstring tests
```python
def win_probability():
    """Return a simple estimate.

    >>> win_probability()
    0.5
    """
    return 0.5
```
`doctest` runs these examples directly from documentation, ensuring the narrative and code stay in sync.

Quality-control tools catch bugs early so your match intelligence remains credible.
