## Model Chunk
This chunk has a list of models which contain a hash and the number of meshes.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash ID. |
| -0x04 | 4 | UInt32| Mesh Count. |
| -0x08 | 4| UInt32| Unknown. |

## Material Chunk
This chunk contains hashes for texture IDs mapped to meshes. The structure varies between presets the mesh used (determined by the preset hash in the mesh chunk)

## Mesh Chunks
Contains information on the model meshes. 0x40 bytes in size.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash ID. |
| -0x04 | 4 | UInt32| Offset to indices/faces. Relative to the mesh buffer chunk. |
| -0x08 | 2 | UInt16| Index Count. |
| -0x0A | 2 | UInt16| [Index Format](https://github.com/KillzXGaming/LM3_Research/wiki/Model-Chunks#index-format) |
| -0x0E | 4 | UInt32| Vertex Count. |
| -0x12 | 1 | Byte| Unknown. |
| -0x13 | 1 | Byte| Material Lookup Pointer Count. |
| -0x14 | 2 | UInt16| Padding. |
| -0x16 | 2 | UInt16| Unknown. (shifts by 4 each mesh) |
| -0x18 | 2 | UInt16| Unknown. |
| -0x1A | 4 | UInt32| Material Hash. |
| -0x1E | 4 | UInt32| Material Extra Hash. |
| -0x22 | 4|  UInt32| Unknown. |
| -0x26 | 4 | UInt32| Unknown. 0xFFFF for static meshes without weight table/pointer.|
| -0x28 | 2 | UInt16| Unknown. |
| -0x2A | 4 | UInt32| Unknown. |

### Index Format
| Value | Type|
| --- | --- |
| -0x0000 | UInt16|
| -0x4000 | UInt32|
| -0x8000 | Byte|

### Index Table

To read faces, you use the mesh buffer chunk and seek the indices offset in the mesh header. Look through the indices count and read them based on the type.



## Vertex Pointers

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Offset to weight table if used (toggled in mesh  chunk) |
| -0x04 | 4 | UInt32| Offset to vertex table. |
| -0x08 | 4 | UInt32| Offset to some sort of table. Unsure the purpose for this. |


## Mesh Buffer

### Weight Table

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | Byte[4]| Array of 4 indices. |
| -0x04 | 16 | Float[4] | Array of 4 weights. |

### Vertex Table

Usually these entries are 0x30. Sizes and data will depend on format in mesh chunk. 

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 12 | Float[4] | Position. |
| -0x0C | 4| Float | TexCoordU. |
| -0x10 | 12 | Float[3] | Normals. |
| -0x1C | 4| Float | TexCoordV. |
| -0x20 | 16| Float[4] | Tangent. |