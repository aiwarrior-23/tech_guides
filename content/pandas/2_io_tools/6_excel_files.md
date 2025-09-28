# Excel Files: Syncing with Coaches’ Workbooks

Coaching staff love Excel for rota planning and drill logs. pandas connects smoothly via `read_excel` and `to_excel`.

```python
workbook = pd.ExcelFile("data/team_analysis.xlsx")
workbook.sheet_names

workload = workbook.parse("BowlingWorkload")
workload.head()
```

Alternatively, read directly when you know the sheet.

```python
batting_plan = pd.read_excel(
    "data/team_analysis.xlsx",
    sheet_name="BattingPlan",
    usecols="A:E",
    dtype={"Runs": "Int64"}
)
```

## Writing to multiple sheets
```python
with pd.ExcelWriter("exports/match_pack.xlsx", engine="xlsxwriter") as writer:
    innings.to_excel(writer, sheet_name="Batting", index=False)
    bowling.to_excel(writer, sheet_name="Bowling", index=False)
    overs.to_excel(writer, sheet_name="Overs", index=False)
```

### Excel playbook
- Specify `engine="openpyxl"` for `.xlsx` reads/writes in modern Excel.
- Preserve formulas by writing to a new sheet and avoiding existing formula cells.
- Share the Excel export with coaches while you keep pandas as the single source of truth.
