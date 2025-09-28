# Methods of File Objects: Tools in the Scorer’s Desk Drawer

File objects provide methods for fine-grained control—essential when the scorer jumps between sections of a bulky scorebook.

## Reading everything at once
```python
with open("innings.txt", "r", encoding="utf-8") as sheet:
    data = sheet.read()
print(len(data))
```
`read()` returns the entire contents as a single string—useful for quick analyses.

## Reading fixed chunks
```python
with open("innings.txt", "r", encoding="utf-8") as sheet:
    powerplay = sheet.read(120)
    next_piece = sheet.read(60)
print(powerplay)
print(next_piece)
```
Passing a size reads that many characters, ideal for slicing the innings into segments like powerplay, middle, and death overs.

## Moving the cursor with `seek()` and checking with `tell()`
```python
with open("innings.txt", "r", encoding="utf-8") as sheet:
    sheet.seek(0)
    print(sheet.readline())          # first line
    sheet.seek(0, 2)                 # jump to end
    position = sheet.tell()
print(f"File length: {position} characters")
```
`seek()` repositions the file pointer; pairing it with `tell()` reveals the current location—handy when you revisit a specific over.

## Flushing writes early
```python
with open("live_log.txt", "w", encoding="utf-8") as log:
    log.write("Over 1: dot ball\n")
    log.flush()  # force write to disk immediately
```
`flush()` pushes the buffer to disk, ensuring the update survives even if the laptop battery dips mid-innings.

Exploring these methods makes file objects behave like responsive scoring assistants.
