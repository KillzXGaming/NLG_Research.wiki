Scripts control various data like object placement, lighting, execution of cutscenes and many other things.

## Chunk List

A list of all the chunks used in this section.

| Type| Description |
| --- | --- |
| -0x5011| [Script Hash Bundles](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-hash-bundles)|
| -0x5012| [Script Data](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-data)|
| -0x5013| [Script Header](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-header)|
| -0x5014| [Script Functions](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#script-functions)|
| -0x5015| [Unknown Section](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#unknown-section)|

## Script Functions

These execute code from a start index from the script data code section.
The game then reads the code until it reaches the operation code `0xC` to end.

Count = Data Size / 12.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash. |
| -0x04 | 4 | UInt32| Code Start Index. |
| -0x08 | 2 | UInt16| Unknown. Usually 0x0000 or 0x0001 or 0x0002 |
| -0x0A | 2 | UInt16| Unknown. Usually 0x0000 or 0x0001 or 0x0002 |

## Script Hash Bundles

A list of hashes that link to multiple elements and/or scripts.
To read these, you read until the end of the data chunk.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Count |
| -0x04 | 4 | UInt32| Hashes[Count]. |

## Script Header

Count = Data Size / 8. Each script can have their own hash table chunk.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Hash. Often string "Global" |
| -0x04 | 4 | UInt32| Unknown. (some buffer size related to 0x5015? Usually 0) |

## Unknown Section

This section is not usually used and may regard the 0x4 entry in script header.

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
| -0x00 | 4 | UInt32| Hash of type. "COGScriptInterpreter" for level data. |
| -0x04 | 4 | UInt32| Code Size.  |
| -0x08 | 4 | UInt32| Raw Data Size. |
| -0x0C | 4 | UInt32| String Table Size. |

The after the header is the data section then code data, then string table. 

Executing a script file can be done based on this sample code:

```c

//Section 0x5014

struct Function
{
	uint Hash;
	uint CodeStartIndex;
	ushort Flag1; //0x0002
	ushort Flag2; //0x0002
}

//Section 0x5012

void ExecuteScript(Function function)
{
	uint hashType;
	uint codeSize;
	uint dataSize;
	uint stringTableSize;
	
	//Skip data and read the code
	//Each function has a start index, which the index multiplies by 2
	SeekBegin(0x10 + dataSize + (function.CodeStartIndex * 2));
	
	while (true) //Code loops until op code 0xc is reached
	{
		ushort code;
		//Code/reg value
		uint value = code & 0xffff03ff;
		//Operation type
		uint operation = code >> 10;
		switch (operation)
		{
			case 0: //read data from data section. Can be float or hash.
				data = read(0x10 + value * 4);
				break;
			case 1: break; //Unknown
			case 2: break; //Unknown
			case 3: break; //Unknown
			case 4:  //set value
				data = value;
				break;
			case 7: //Sets a special command to run. Can set vector types from previously read data
                               break; 
			case 8: break; //Unknown
			case 9: break; //Unknown
			case 0xa: break; //Unknown
			case 0xb: break; //No operation
			case 0xc: 
				//code may close here.
				//There is extra code here for applying values
				//Under certain conditions, some values may contiue to keep reading code.
				//Unsure how it works yet
				return;
			case 0xd: break; //Unknown
			case 0xe:  //Sets a data pointer. Todo these seem to use some other region to store pointer info 
                             (int*)data += val * 4 + 4;
                             break; 
			case 0xf: break; //Unknown
			case 0x10: //MOV
                             //Last 2 operations will be a pointer and a read or set value
                             pointer = data[-8] 
                             value = data[-4]
                             //Apply value at pointer
                             if (value == 4) //move 4 bytes
                                  (int*)data[-8] = value;
                             if (value == 2) //move 2 bytes
                                  (int*)data[-8] = (short)value;
                             if (value == 1) //move 1 byte
                                  (int*)data[-8] = (byte)value;
		             break; //MOV
			case 0x11: break; //Unknown
			case 0x12: break; //Unknown
			case 0x13: break; //Unknown
			case 0x14: break; //Unknown
			case 0x15:  //Shifts a data pointer
                             (int*)data[-4] += val;
                             break; 
			case 0x16: break; //Unknown
			case 0x17: break; //Unknown
			case 0x18: break; //Unknown
			case 0x19: break; //Unknown
			case 0x1a: break; //Unknown
			case 0x1b: break; //Unknown
			case 0x1c: break; //Unknown
			case 0x1d: break; //Unknown
			case 0x1e: break; //Unknown
			case 0x1f: break; //Unknown
			case 0x20: break; //Unknown
			case 0x21: break; //Unknown
			case 0x22: break; //Unknown
			case 0x23: break; //Unknown
			case 0x24: break; //Unknown
			case 0x25: break; //Unknown
			case 0x26: break; //Unknown
		}
	}
}


```

## Operation types

| Type|Value|Info|
| --- | --- |--- |
| -0x0| READ| Reads Data by multplying value * 4 from data section. |
| -0x1| UNKNOWN| |
| -0x2| UNKNOWN| |
| -0x3| UNKNOWN| |
| -0x4| SET| Sets a value directly. |
| -0x5| UNKNOWN| |
| -0x6| UNKNOWN| |
| -0x7| CMD| [Runs a command](https://github.com/KillzXGaming/NLG_Research/wiki/Script-File#command-types) |
| -0x8| UNKNOWN| |
| -0x9| UNKNOWN| |
| -0xA| UNKNOWN| |
| -0xB| NOOP| No operation| |
| -0xC| EXEC| Applies current values and may close current function depending on some code. |
| -0xD| UNKNOWN| |
| -0xE| POINTER | Sets the inital code position.|
| -0xF| UNKNOWN| |
| -0x10| MOV| Uses the pointer from 0x15 and applies it to the previous READ value. |
| -0x11| UNKNOWN| |
| -0x12| UNKNOWN| |
| -0x13| UNKNOWN| |
| -0x14| UNKNOWN| |
| -0x15| POINTER SHIFT| Shifts current code position with a pointer value |
| -0x16| UNKNOWN| |
| -0x17| UNKNOWN| |
| -0x18| UNKNOWN| |
| -0x19| UNKNOWN| |
| -0x1a| UNKNOWN| |
| -0x1b| UNKNOWN| |
| -0x1c| UNKNOWN| |
| -0x1d| UNKNOWN| |
| -0x1e| UNKNOWN| |
| -0x1f| UNKNOWN| |
| -0x20| UNKNOWN| |
| -0x21| UNKNOWN| |
| -0x22| UNKNOWN| |
| -0x23| UNKNOWN| |
| -0x24| UNKNOWN| |
| -0x25| UNKNOWN| |
| -0x26| UNKNOWN| |

## Command types

| Type|Value|Info|
| --- | --- |--- |
| -57| BOOL| Sets data behind it as a boolean |
| -21| LIST_ITEM | Creates a list item to be added from command 424 |
| -434| LIST_ADD| Adds the previously made list item to a list |
| -560| MATRIX| Sets data behind it as a matrix 4x4 (16 floats) |
| -821| VEC3| Sets data behind it as a vector 3 (3 floats) |
| -824| VEC4| Sets data behind it as a vector 4 (4 floats) |