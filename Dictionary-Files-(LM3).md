LM3 uses .dict files to lookup data with .data files. 

The format is an updated version of dark moon's format which is currently have been used in many NLG games, back since Wii. This format has additional changes such as new header structure, additional chunk table, many more file entries (over 120 total over the original 7), and tons more changes within the chunks themselves. 

## Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Magic. Always 0x5824F3A9 |
| -0x04 | 2 | UInt16| Unknown |
| -0x06 | 1 | Byte | Value = 1 if files are compressed. |
| -0x07 | 1 | Byte | padding. |
| -0x08 | 4 | UInt32 | Largest block size. |
| -0x0C | 1 | Byte | Number of block entries. |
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

Next is the actual block chunks. These are 0x10 bytes in length.
The first 52 blocks are used for chunk tables. Usually they may duplicate the tables between files or leave them empty.

## Block Entry

**Note compression is ZLIB**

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
These are the actual files which were packed into the dictionary.

**Note these are in files 0 - 52!**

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
| -0x00 | 2 | UInt16 | Chunk Type. |
| -0x02 | 2 | UInt16 | Flags. |
| -0x04 | 4 | UInt32| Chunk Size. |
| -0x08 | 4 | UInt32| Chunk Offset. |

The flags value determines which block to index to. Currently the specific value for LM3 is unknown.

## Chunk Types

File specific chunks (always 8 in size. Has magic and then hash.

| Value | Type |
| --- | --- |
| -0x5000 | Script File |
| -0xB500 | Texture File |
| -0xB000 | Model File |
| -0x7000 | Animation File |

Data chunks

| Value | Type |
| --- | --- |
| -0xB501 | TextureHeader|
| -0xB502 | TextureData|
| -0xB001| Model Matrix |
| -0xB002| Model Data |
| -0xB003| Mesh Data |
| -0xB004| Vertex Pointers |
| -0xB005| Mesh Buffers |
| -0xB006| Material Data (Start of the model data) | 
| -0xB007| MeshIndices |
| -0xB333| MaterialPresetStrings |
| -0xB400| ShaderData |
| -0x7101| Animation Header (0x20 is frame count)|
| -0x7102| Animation Hashes and some additional data.|
| -0x7103| Animation Key Data|
| -0x7104| Animation Frame Data? uints with frames|
| -0x7105| Animation Hashes + a uint next to each one. |
| -0x7106| Animation Frame Data? ushort with frames. Not always used. Counter at 0x24 in header.|

## Chunk Data
[- Models](https://github.com/KillzXGaming/LM3_Research/wiki/Model-Chunks)
[- Textures](https://github.com/KillzXGaming/LM3_Research/wiki/Texture-Chunk)