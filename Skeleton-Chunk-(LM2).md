This section contains info on bones used by a model to be animated by a skeleton animation (chunk 0x7000)

## Chunk List

A list of all the chunks used in this section.

| Type| Description |
| --- | --- |
| -0x7101| Skeleton Header|
| -0x7102| Bone information (hashes, parenting, etc).|
| -0x7103| Skeleton Bone Coordinate Data (Local)|
| -0x7104| Animation Frame Data? uints with frames|
| -0x7105| Bone Hashes and IDs|

## Bone Hash List

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Bone Hash. |
| -0x04 | 4 | UInt32| Bone Index. |


