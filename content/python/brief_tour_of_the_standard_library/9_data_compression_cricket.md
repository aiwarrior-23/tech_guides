# Data Compression: Packing Match Archives for Travel

Modules like `gzip` and `zipfile` shrink data so analysts can carry entire seasons on the road without bulky storage.

## Compressing a scorecard
```python
import gzip

with gzip.open("scorecard.json.gz", "wt", encoding="utf-8") as zipped:
    zipped.write(scorecard_json)
```
`gzip.open` writes compressed text, perfect for emailing large reports.

## Bundling files with `zipfile`
```python
from zipfile import ZipFile

with ZipFile("tour_archive.zip", "w") as archive:
    archive.write("summary.txt")
    archive.write("wagon_wheel.png")
```
`ZipFile` collects multiple assets into a single package for easy sharing.

Compression modules keep your cricket archives portable without sacrificing detail.
