# Reading and Writing Files: Archiving Match Diaries

File I/O lets us store scorecards, commentary, and training logs on disk—like keeping thick diaries from every tour.

## Writing a match summary
```python
summary = "India chase 182 with 4 balls to spare."
with open("match_summary.txt", "w", encoding="utf-8") as report:
    report.write(summary)
```
`with` ensures the file closes automatically, even if the innings is interrupted.

## Appending new notes
```python
with open("match_summary.txt", "a", encoding="utf-8") as report:
    report.write("\nPlayer of the Match: Harmanpreet Kaur")
```
Mode `"a"` adds content to the end—like continuing the diary entry after the presentation ceremony.

## Reading lines back
```python
with open("match_summary.txt", "r", encoding="utf-8") as report:
    for line in report:
        print(line.strip())
```
Iterating over the file yields each line in order, great for replaying commentary ball by ball.

File handling keeps cricket narratives safe long after the cheers fade.
