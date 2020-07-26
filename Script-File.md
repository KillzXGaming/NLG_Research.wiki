Scripts control various data like object placement, lighting, execution of cutscenes and many other things.

## Chunk List

A list of all the chunks used in this section.

| Type| Description |
| --- | --- |
| -0x5011| [Script Element Bundles](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-element-bundles)|
| -0x5012| [Script Data](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-data)|
| -0x5013| [Script Info](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-info)|
| -0x5014| [Script Elements (Lambdas, script references, etc)](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-element)|
| -0x5015| [Unknown Section](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#unknown-section)|

## Hash Examples

Many things are referenced by hashes.

`Global.$lambda1`

`Global.$lambda2`

`Global.$lambda3`

`Global`

External cut-scenes

`Art/Levels/Common/Art/NIS/Loading_Screen/Loading_Screen.nlg`

`Art/Props/Common/Gameplay/VacuumNozzle/VacuumNozzle.nlg`

These are just a few examples of how these hashes may look like.


## Script Element

Count = Data Size / 12.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash. |
| -0x04 | 4 | UInt32| Operation Index. |
| -0x08 | 2 | UInt16| Unknown. Usually 0x0000 or 0x0001 or 0x0002 (Maybe field types?) |
| -0x0A | 2 | UInt16| Unknown. Usually 0x0000 or 0x0001 or 0x0002 (Maybe field types?) |

## Script Element Bundles

A list of hashes that link to multiple elements and/or scripts.
To read these, you read until the end of the data chunk.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Count |
| -0x04 | 4 | UInt32| Hashes[Count]. |

## Script Info

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash. |
| -0x04 | 4 | UInt32| Unknown. (Always 0?) |

## Unknown Section

Count = Data Size / 12.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash. |
| -0x04 | 4 | UInt32| Unknown. (0x5560CC24) |
| -0x08 | 4 | UInt32| Offset for unknown purpose (increases by 12). |


## Script Data

The header is 16 bytes and includes section sizes.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Unknown. |
| -0x04 | 4 | UInt32| Operation Section Size.  |
| -0x08 | 4 | UInt32| Data Section Size. |
| -0x0C | 4 | UInt32| String Section Size. |

The after the header is the data section. following the operation section then the string section.
Some files will not use a data section and only have operations.

You first need to read the operation data. Here you seek the header size (16) + the data section size.

Operation codes are not known currently, however they seem to be a list of ushorts. Elements index these for when they start their operations.


=
