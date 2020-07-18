This section contains info on bones used by a model to be animated by a skeleton animation (chunk 0x7000)

## Chunk List

A list of all the chunks used in this section.

| Type| Description |
| --- | --- |
| -0x7101| [Skeleton Header](https://github.com/KillzXGaming/NLG_Research/wiki/Skeleton-Chunk-(LM2)#skeleton--header)|
| -0x7102| [Bone information (hashes, parenting, etc).](https://github.com/KillzXGaming/NLG_Research/wiki/Skeleton-Chunk-(LM2)#bone-information)|
| -0x7103| [Bone Coordinate Data (Local)](https://github.com/KillzXGaming/NLG_Research/wiki/Skeleton-Chunk-(LM2)#bone-coordinates)|
| -0x7104| [Bone Index List](https://github.com/KillzXGaming/NLG_Research/wiki/Skeleton-Chunk-(LM2)#bone-index-list)|
| -0x7105| [Bone Hashes and IDs](https://github.com/KillzXGaming/NLG_Research/wiki/Skeleton-Chunk-(LM2)#bone-hash-list)|

## Skeleton  Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Bone Count. |
| -0x04 | 4 | UInt32| Unknown (0). |
| -0x08 | 4 | UInt32| Unknown (0). |
| -0x0C | 4 | UInt32| Unknown (0). |
| -0x10 | 4 | UInt32| Bone Index List Count |
| -0x14 | 4 | UInt32| Unknown (0). |
| -0x18 | 4 | UInt32| Unknown (0). |

##  Bone information 

**Size = 12 * Bone Count**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Bone Hash. |
| -0x04 | 2 | Int16| Parent Index. |
| -0x06 | 2 | UInt16| Total Child Count. |
| -0x08 | 2 | UInt16| Bone Index. |
| -0x0A | 2 | Byte| Child Count. |
| -0x0B | 2 | Byte| Unknown. |

## Bone Coordinates

**Size = 8 * Bone Count**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 16| Float[4]| Quaternion. |
| -0x10 | 12| Float[3]| Translation. |
| -0x1C | 12| Float[3]| Scale. |

## Bone Index List

A list of bone indices with an unknown purpose. May not include the root bone.

**Size = 4 * Bone Index List Count**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Bone Index. |


## Bone Hash List

**Size = 8 * Bone Count**

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Bone Hash. |
| -0x04 | 4 | UInt32| Bone Index. |