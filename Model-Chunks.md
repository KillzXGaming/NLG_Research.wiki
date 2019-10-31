## Model Info Chunk
This chunk contains hashes for texture IDs mapped to meshes. Although it's unclear how the chunk is structured and what texture to map to which mesh.

## Mesh Chunks
Contains information on the model meshes. 0x40 bytes in size.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash ID. |
| -0x04 | 4 | UInt32| Offset to indices/faces. Relative to the mesh buffer chunk. |
| -0x08 | 2 | UInt16| Index Count. |
| -0x0A | 2 | UInt16| Index Format. |
| -0x0E | 4 | UInt32| Vertex Count. |
| -0x12 | 4 | UInt32| Unknown. |
| -0x16 | 2 | UInt16| Unknown. (shifts by 4 each mesh) |
| -0x18 | 2 | UInt16| Unknown. |
| -0x1A | 8 | UInt64| Format. |
| -0x22 | 4| UInt32| Unknown. |
| -0x26 | 4 | UInt32| Unknown. 0xFFFF for static meshes without weight table/pointer.|
| -0x28 | 2 | UInt16| Unknown. |
| -0x2A | 4 | UInt32| Unknown. |
