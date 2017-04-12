# A note on parameters

All parameters are 16bit big endian otherwise noted. The main exception is channel, it's a single byte, and pitch bend, which is a compound parameter. Note parameter 0xFFFF makes the given command global, otherwise all commands are local.

### Complex values

Complex values are 32 bit long. Bit 0 of Byte 0 is the sign, which enables plus and minus values. The rest of byte 0 and 1 is coarse tuning. Byte 2 and 3 is fine tuning.

# Main commands and their parameters:

## null

* Code: 0x00
* Parameters: none

Does nothing, placeholder.

## keyOn

* Code: 0x01
* Parameters: Channel [byte 1], Note [byte 2/3], Velocity [byte 4/5](default is 0xFFFF), Expressive value X[byte 6/7](default is 0x0000), Expressive value Y[byte 8/9](default is 0x0000)

Plays the Note on the synth on the given Channel by the given Velocity. Expressive values can be used for positions, muting, etc. Note Global is disabled.

## keyOff

* Code: 0x02
* Parameters: Channel [byte 1], Note [byte 2/3], Velocity [byte 4/5](default is 0xFFFF), Expressive value X [byte 6/7](default is 0x0000), Expressive value Y [byte 8/9](default is 0x0000)

Stops the Note on the synth on the given Channel by the given Velocity. Expressive values can be used for positions, muting, etc.

## aftertouch

* Code: 0x03
* Parameters: Channel [byte 1], Note [byte 2/3], Velocity [byte 4/5](default is 0xFFFF)

Same as MIDI aftertouch. Monophonic is via Global Note.

## exprX

* Code: 0x04
* Parameters: Channel [byte 1], Note [byte 2/3], Expressive value X [byte 4/5](default is 0x0000)

Same as aftertouch but for Expressive value X.

## exprY

* Code: 0x04
* Parameters: Channel [byte 1], Note [byte 2/3], Expressive value Y [byte 4/5](default is 0x0000)

Same as aftertouch but for Expressive value Y.

## pitchBend

* Code: 0x05
* Parameters: Channel [byte 1], Note [byte 2/3], Complex value [byte 4/5+6/7]

Bends the note by the given complex value.

## ctrlCh

* Code: 0x06
* Parameters: Channel [byte 1], Note [byte 2/3], Control [byte 4/5], Value [byte 6/7]

Control change. Control naming can be supported by various file formats. Backwards compatible with MIDI

## ctrlChCV

* Code: 0x07
* Parameters: Channel [byte 1], Note [byte 2/3], Control [byte 4/5], Complex value [byte 6/7+8/9]

Control change with complex values. Needs a bit of workaround for MIDI compatibility.

## prgCh

* Code: 0x08
* Parameters: Channel [byte 1], Note [byte 2/3], Bank [byte 4/5], Program [byte 6/7]

Program change. Per note support is optional.

## sysEx

* Code: 0x09
* Parameters: MIDI command [byte 1], Undefined [byte 2-9]

Primarily for backwards compatibility with MIDI, can be used for other purposes. The undefined space can carry additional commands

## midi

* Code: 0x0A
* Parameters: Channel [byte 1], Full MIDI message [byte 2-5]

Sends a MIDI command to the channel.

## reset

* Code: 0x0F
* Parameters: None

Resets the synth or the controller.

# File Commands

Standardized commands for file serialization. These should not be sent out to the device while playing back and only be used by the program.

## wait

* Code: 0xF0
* Parameters: Length [byte 1-4]

The time between two command parsing in 100 microseconds.

## signature

* Code: 0xF1
* Parameters: Channel[byte 1], Key [byte 2], Clef [byte 3], BPM [byte 4/5], Time signature [byte 6/7], Mode [byte 8/9]

Time signature, key, etc. Supports polyrhythm.