Mario strikers uses .glg and .rlg files for model data. The same structures are also used for Punch Out Wii and eventually updated for newer NLG like Luigi's Mansion 2/3. 

Offsets are always relative to the section if they have any.

## Header

### Section Common Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16| Flags. |
| -0x02 | 2 | UInt16| Type ID. |
| -0x04 | 4 | UInt32| Section Size. |

**If the file is RLG make sure to align by 4 at the end.**

NLG uses this structure often to go through every single section in the file. The very first one, the size will always go to the end of the file. 
These will loop through many sub sections and the type ID determines the section used.
The same structure setup is used for other file types too like animations. 

### Type IDs

| Value| Type |
| --- | --- | 
| -0xB002| Matrix Data|
| -0xB003| Model Data|
| -0xB004| Mesh Data|
| -0xB005| Vertex Attributes |
| -0xB006| Vertex Data|
| -0xB007| Index Data |
| -0xB008|  Skeleton Data | 
| -0xB00B|  Bone Mesh Hashes | 
| -0xB00A|  Bone Data| 
| -0xB00C|  Unknown Data (at end of file) | 
| -0xB016| Material Data |

Typically rlg and glg files have section ordered like this.

- Material Data
- Index Data
- Vertex Data
- Vertex Attributes
- Mesh Data
- Model Data
- Matrix Data
- Skeleton Data
- Bone Mesh Hashes (number of total meshes)
- Bone Data
- Unknown section (end of file)

### Matrix Data

I am unsure the purpose but this section has 16 floats, possibly of a 4x4 matrix.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 16 | Float[16]| Matrix values? |

### Model Data (GLG)

**Model Count = SectionSize / 16**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Mesh Count |
| -0x04 | 4 | UInt32| Hash ID |
| -0x08 | 4 | UInt32| Unknown |
| -0x0A | 4 | UInt32| Unknown (0) |

### Model Data (RLG)

**Model Count = SectionSize / 12**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash ID |
| -0x04 | 4 | UInt32| Mesh Count |
| -0x08 | 4 | UInt32| Unknown |


### Mesh  Data (RLG)

**Mesh Count = SectionSize / 48**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Index Start Offset |
| -0x04 | 4 | UInt32 | Index Flags|
| -0x08 | 1| Byte| [Face Type](https://github.com/KillzXGaming/NLG_Research/wiki/Mario-Strikers-GLG-RLG#face-type)|
| -0x09 | 1| Byte| Attribute Count|
| -0x0A | 4 | UInt32 | Unknown |
| -0x0E | 4 | UInt32 | Material Hash ID|
| -0x12 | 4 | UInt32 | Mesh Hash ID|
| -0x16 | 4 | UInt32 | Unknown |
| -0x1A | 4 | UInt32 | Unknown |
| -0x1E | 4 | UInt32 | Material Offset|
| -0x22 | 4 | UInt32 | Unknown |
| -0x26 | 4 | UInt32 | Unknown |
| -0x2A | 6 | Byte[6]| Unknown |

### Index Flags
| Value | Type | Operation |
| --- | --- | --- | 
| Index Count |  UInt32 | IndexFlags & 0xffffff | 
|[Index Format](https://github.com/KillzXGaming/NLG_Research/wiki/Mario-Strikers-GLG-RLG#face-format) | UInt16 |  IndexFlags >> 24 | 

### Mesh  Data (GLG)

Note this section contains some material data and size will vary.
To determine the size, find the total mesh count of all the models and divide it by section size. 

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32 | Unknown (0) |
| -0x04 | 2 | UInt16 | [Index Format](https://github.com/KillzXGaming/NLG_Research/wiki/Mario-Strikers-GLG-RLG#face-format)|
| -0x06 | 4 | UInt32 | Index Start Offset |
| -0x0A | 2 | UInt16 | Index Count |
| -0x0C | 1 | Byte | [Face Type](https://github.com/KillzXGaming/NLG_Research/wiki/Mario-Strikers-GLG-RLG#face-type) |
| -0x0D | 1 | Byte | Attribute Count |
| -0x0E | 4 | UInt32 | Unknown |
| -0x12 | 4 | UInt32 |  Material Hash ID |
| -0x16 | 4 | UInt32 |  Unknown  |
| -0x1A | 4 | UInt32 |  Unknown  |
| -0x1E | 4 | UInt32 |  Unknown  |
| -0x22 | 4 | UInt32 |  Material Offset|
| -0x26 | 4 | UInt32 |  Unknown  |
| -0x2A | 4 | UInt32 |  Texture Hash ID (Often diffuse) |
| -0x2e | 4 | UInt32 |  Unknown   |

Below may include more data and may vary between material hash the mesh uses.

#### Face Format

| Value| Type |
| --- | --- | 
| -0x00| UInt16|
| -0x8000| Byte|

#### Face Type

| Value| Type |
| --- | --- | 
| -0x00| Triangles|
| -0x01| Triangle Strips|

## Vertex Attribute (RLG)

**Attribute Count = SectionSize / 8**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Offset |
| -0x04 | 1 | Byte| Unknown (Maybe flags that determine the type) |
| -0x05 | 1 | Byte| Stride|
| -0x06 | 2 | UInt16| Unknown|

## Vertex Attribute (GLG)

**Attribute Count = SectionSize / 6**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Offset |
| -0x04 | 1 | Byte| Type |
| -0x05 | 1 |Byte| Stride|

## Vertex Data

For vertex data you go to the section. Then loop through mesh vertex count and attribute.
Use the attribute offsets and use the stride to determine the size of each vertex value.

If the stride = 12, it's typically floats for positions and normals. 
Texture coordinates use Unorm (ReadUInt16 / 1024)
Weights use 4 floats (16 stride)
Indices use 4 bytes

Normals may use a stride of 3. This uses 3 bytes for normals. 
(ReadSByte / 255f)

## Index Data
Go through each mesh and seek through each index offset. Read the data based on the format and count in the mesh data.


## Material Data
To find a meshes proper material, you seek the material offset in the mesh data. Often it may start with a diffuse texture first (RLG files). The structure and data varies between files.

## Skeleton Data

This section simply stores all the bone and hash data. After the section header is followed by bone hash section.

### Bone Mesh Hashes

**Hash Count = SectionSize / 4**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | Varies | UInt32[Number of bones mesh uses] | Bone Hash ID|

### Bone Data

**Bone Count = SectionSize / 68**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4| UInt32 | Bone Hash ID|
| -0x04 | 4| Float| Unknown|
| -0x08 | 4| Float| Unknown|
| -0x0C | 4| Float| Unknown|
| -0x10 | 4| Float| Unknown (0)|
| -0x14 | 4| Float| Scale X ?|
| -0x18 | 4| Float| Scale Y ?|
| -0x1C | 4| Float| Scale Z ?|
| -0x20 | 4| Float| Unknown (0)|
| -0x24 | 4| Float| Rotate X ?|
| -0x28 | 4| Float| Rotate Y ?|
| -0x2C | 4| Float| Rotate Z ?|
| -0x30 | 4| Float| Unknown (0)|
| -0x34 | 4| Float| Translate X|
| -0x38 | 4| Float| Translate Y|
| -0x3C | 4| Float| Translate Z|
| -0x40 | 4| Float| Unknown (1 or 0.9)|
