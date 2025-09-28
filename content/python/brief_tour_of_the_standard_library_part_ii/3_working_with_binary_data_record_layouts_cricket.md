# Working with Binary Data Record Layouts: Decoding Sensor Feeds

Modules like `struct` and `array` read binary data from radar guns, bat sensors, or broadcast feeds—much like tech analysts decoding raw ball-tracking packets.

## Unpacking a binary record
```python
import struct

packet = b"\x00\x05\x00\x3c"
balls, speed = struct.unpack(">HH", packet)
print(balls, speed)
```
`struct.unpack` converts the bytes into integers using a specified format.

## Efficient numeric arrays
```python
from array import array

speeds = array("f", [137.5, 139.2, 141.0])
```
`array` stores numbers compactly, saving memory when you log every delivery.

Binary tools keep high-frequency sensor data tidy and fast to process.
