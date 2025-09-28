# Cython: Compiling Custom Loops

When pure Python loops crawl, translate them to Cython.

Steps:
1. Create a `.pyx` file with typed loops (e.g., iterate through deliveries to compute custom metrics).
2. Build an extension using `setuptools` or IPython's `%%cython` magic.
3. Call the compiled function from pandas.

Example skeleton inside a notebook:
```python
%load_ext cython

%%cython
cdef double total = 0
for run in runs:  # typed memoryview of ints
    total += run
return total
```

Use when Numba isn’t enough or when you need to integrate with C libraries.
