LM3 uses .dict files to lookup data with .data files. 

## Footer

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Magic. Always 0x5824F3A9 |
| -0x04 | 2 | UInt16| Unknown |
| -0x06 | 1 | Byte | Value = 1 if files are compressed. |
| -0x07 | 1 | Byte | padding. |
| -0x08 | 4 | UInt32 | Largest file. |
| -0x0C | 1 | Byte | Number of file entries. |
| -0x0D | 1 | Byte | Number of chunk info entries. |
| -0x0E | 1 | Byte | Number of string entries. Always 3. |
| -0x0F | 1 | Byte | padding. |

## Chunk info

Next is an array of sections that store info for chunk tables. They are 0x18 bytes in length and is fixed to 52 of these.
Currently all the data in these are unknown.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Unknown |
| -0x04 | 4 | UInt32| Unknown |
| -0x08 | 4 | UInt32| Unknown |
| -0x0C | 4 | UInt32| Unknown |
| -0x10 | 4 | UInt32| Unknown |
| -0x14 | 4 | UInt32| Unknown |

Next is the actual file chunks. These are 0x10 bytes in length.
The first 52 files are used for chunk tables. Usually they may duplicate the tables between files or leave them empty.

## File Entry

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Offset |
| -0x04 | 4 | UInt32| Decompressed Size|
| -0x08 | 4 | UInt32| Compressed Size|
| -0x0C | 4 | UInt32| Unknown |


## Chunk Table

Chunk tables are very important to map out the data in the file entries. These contain offsets, sizes, and identifiers for the section being used.

First it loops though entries with the magic 0x2001301.
Inside these chunks usually contain a identifier and a hash for the object.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Magic. Always 0x2001301 |
| -0x04 | 4 | UInt32| Chunk Size. Usually 8. |
| -0x08 | 4 | UInt32| Chunk Type. |
| -0x0C | 4 | UInt32| Unknown |
if (not last entry this appears!
| -0x10 | 4 | UInt32| Unknown |

Next is the sub chunks which contain the main data.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Chunk Type. |
| -0x04 | 4 | UInt32| Chunk Size. |
| -0x08 | 4 | UInt32| Chunk Offset. |
