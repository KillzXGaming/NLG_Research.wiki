This chunk is type 0x7000 and does not use sub chunks but direct data offsets/sizes in the file chunk table.

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Unknown (always 0?)|
| -0x04 | 2 | UInt16| Track Count|
| -0x06 | 2 | UInt16| Frame Count|
| -0x08 | 4 | Float| Duration|
| -0x0C | 4 | UInt32| Unknown (always 0?)|

After is a list of all the tracks from the track count.

## Track

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash|
| -0x04 | 1|  UByte| Index|
| -0x05 | 1|  Byte| Unknown |
| -0x06 | 1| Byte| Type|
| -0x07 | 1| Byte| Opcode|
| -0x08 | 4 | UInt32| Data Offset (relative to start of header) |

Next is the data which uses the track's data offset from the start of the animation header.
