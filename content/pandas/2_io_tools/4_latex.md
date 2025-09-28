# LaTeX: Publishing Match Reports with Typeset Tables

High-end reports often require LaTeX tables. pandas can generate them directly, saving hours before presentation deadlines.

```python
latex_table = innings.to_latex(
    columns=["runs", "balls", "fours", "sixes"],
    caption="Key batting numbers vs Australia",
    label="tab:batting-card",
    bold_rows=True
)
print(latex_table)
```

Save to file for inclusion in your LaTeX document.

```python
with open("exports/batting_card.tex", "w", encoding="utf-8") as f:
    f.write(latex_table)
```

### Tips
- Control floating-point formatting with `float_format="{:.1f}".format` when tables include strike rates.
- Use `column_format"` to align numbers (`"lrrrr"` for left + four right-aligned columns).
- Keep LaTeX special characters (like `&`, `%`) out of player names by cleaning input first.
