## Texture Chunk Header (pointed by the first chunk list in the file table)

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x09 | 4 | UInt32| Magic. (0xE977D350) |
| -0x04 | 4 | UInt32| Hash ID.  |

## Texture Header (pointed by the second chunk list in the file table)

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash ID. (Matches the first chunk header) |
| -0x04 | 2 | UInt16| Width. |
| -0x06 | 2 | UInt16| Height. |
| -0x07 | 1 | UInt8| Unknown. (Always 1) |
| -0x08 | 1 | UInt8| padding. |
| -0x09 | 1 | UInt8| Array Count. 6 for cubemaps. |
| -0x0A | 1 | UInt8| Unknown. |
| -0x0B | 1 | UInt8| [Texture Format.](https://github.com/KillzXGaming/LM3_Research/wiki/Texture-Chunk#texture-format) |
| -0x0C | 1 | UInt8| Unknown. |
| -0x0D | 2 | UInt16| Unknown. |


### Texture Format
| Value | Type|
| --- | --- |
| -0x11| BC1|
| -0x12| BC1_SRGB|
| -0x13| BC2|
| -0x14| BC3|
| -0x15| BC4|
| -0x16| BC5_SNORM|
| -0x17| BC6|
| -0x18| BC7|
| -0x19| ASTC_4x4|
| -0x1A| ASTC_5x4|
| -0x1B| ASTC_5x5|
| -0x1C| ASTC_6x5|
| -0x1D| ASTC_6x6|
| -0x1E| ASTC_8x5|
| -0x1F| ASTC_8x6|
| -0x20| ASTC_8x8|

### Image Data
This part is the next chunk right after the texture header. (0xB502)
