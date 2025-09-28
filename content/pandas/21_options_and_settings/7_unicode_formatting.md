# Unicode Formatting

Ensure names with accents (e.g., “Ñagarjuna”) render correctly by keeping your environment UTF-8 and, if exporting to console, set:
```python
pd.set_option('display.unicode.east_asian_width', True)
```

Helpful when scoring tours in regions with multi-byte characters.
