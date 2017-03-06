# Packet layout:

16 bytes of undefined data (void) casted as such in most situations:

* byte 0: MICP Instruction. Also can determine routing protocols in the case of data transfer.
* byte 1: Device ID for addressing. 0xFF is used for simulcasting, 0x00 is addressing the network itself.
* byte 2: Subdevice ID for addressing. 0xFF is used for simulcasting, 0x00 is addressing the device itself.
* byte 3: Channel ID for addressing. 0xFF is used for simulcasting the channels, 0x00 is addressing the subdevice itself.

* byte 4-5: Note ID. 0xFFFF is for simulcasting the notes, 0x0000 is addressing the channel itself. The standard is that notes begin from 0x0F00 for MIDI compatibility. Microtonal scales do not have to obey this rule.
* byte 6-7: Master parameter, often to either address which parameter group is being addressed or velocity description.

Parameter group, all big endian UInt16 by default (if not noted otherwise):
* byte 8-9: Subparameter X, also the main one. In general the rest is intended for quicker data sending and supplementary data (eg. using a joystick instead of a modulation wheel, loading presets, 3D panning) as the rest of the data will reset if no data passed.
* byte 10-11: Subparameter Y.
* byte 12-13: Subparameter Z.
* byte 14-15: Subparameter W.

Compound parameters: X or Z is for corase tuning, Y or W is for fine tuning. Signedness is set via MICP commands.

Flags: Parameter group field is used as a bitarray.

# Command list:

### 0x00-0x1F
General purpose commands.

* 0x00: Null command. Doesn't do anything.
* 0x01: Note off. Master parameter is velocity, Z and W are in compound mode for initial pitch bend, X and Y are expression parameters (X is position, Y is mute by default).
* 0x02: Note on. Parameter group description is the same as note off.
* 0x03: Poliphonic aftertouch. X and Y are expression parameters. Use simulcast for monophonic mode.
* 0x13: The same, but Z and W are in compound mode for poliphonic pitch bend.
* 0x04: Control change. Master parameter sets the parameter group. If supported by target, individual notes can be targeted.
* 0x14: Control change for backwards compatibility with MIDI. Only Subparameter X is used, and only groups 0-127 are valid. Note ID always ignored.
* 0x05: Program/bank change. Individual notes can be targeted if target supports it. Master parameter sets bank number, X sets the program by default. The whole parameter group can be used in 64 bit big endian mode if 16 bit isn't enough, otherwise try to limit the max number of presets per banks to fit in a UInt16. Character transfer is possible, but all presets must be able to be accessed via numbers for compatibility.
* 0x15: Program change for backwards compatibility with MIDI. Only byte 6 is used for data transfer, rest is set to zeros by default.
* 0x06: Channel pressure for backwards compatibility with MIDI. Only the master value is used.
* 0x07: Pitch bend change. Use master value for backwards compatibility with MIDI (ignores Note ID), use Z and W in compound mode for more precision (doesn't ignore Note ID if device supports it).
* 0x08: System exclusive commands, mainly for backwards compatibility with MIDI.
* 0x09: MIDI over MICP. Commands are packed into bytes 4 to 7.
* 0x0A: MICP Handshake/Info Request.
* 0x0B: Gets given parameters name (if Note ID = 0x0000), or preset name (if note ID = 0xFFFF).
* 0x11: End preset loading over MICP.
* 0x12: Begin preset loading over MICP.

### 0x80-0xBF
User defined command space.

### 0xD0-0xDF 
Data transfer request commands. Master values are used as error codes, subparameter is length of data.

* 0xD0: Data transfer acknowledge.
* 0xD1: End of Data transfer.
* 0xD2: Data package with bytes 4 to 15 carrying the data.
* 0xDA: Data transfer over software if devices are connected in that method.
* 0xDB: Data transfer over bluetooth if devices are connected in that method.
* 0xDC: Data transfer over the MICP port if devices are connected in that method.
* 0xDD: Data transfer through MICP packets over any kind of connection method.
* 0xDE: Data transfer over ethernet if devices are connected in that method.

### 0xE0-0xEF
System commands.

* 0xEF: Reset.

### 0xF0-F
Reserved for files. These commands aren't sent, but used in files for formatting, notation, and time between packets.