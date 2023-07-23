# HzMod packet format

See also: [ChirunoMod packet format](https://github.com/ChainSwordCS/ChirunoMod/wiki/Packet-Format)

**In a given packet, data is ordered like so:**

```
┌───┬───┬───┬───┬───┬───
│ T | L │ L │ L │ D │...
└───┴───┴───┴───┴───┴───
T: Packet Type
L: Length (3 bytes, LE)
D: Data ($Length bytes)
```

## Packet Types
```
0x01: Disconnect
0x02: Set Mode
0x03: TGA
0x04: JPEG
0x7E: Config ("CFGBLK")
0xFF: Debug
```

### "Set Mode" Packet Format (0x02)


### JPEG Packet Format (0x04)

* Header [8 bytes]
  * Horizontal pixel offset [16-bit integer, LE]
  * unused [6 bytes]
* JPEG image data

Notes:
If the offset is greater than or equal to 400 (hex $190) this is the bottom screen. In this case, then subtract 400 from this number to find the relative offset.

## Misc.

Init/Disconnect packets are always expected to be length 0, but other lengths should not be an error.

Settings packets are currently always expected to be length 1, but other lengths should be accepted, with the first byte as the setting value.

Init and Settings packets are sent from the client to the mod. Image packets are sent from the mod to the client. Disconnect and Debug packets may be send by either program, although debug packets sent to the mod will likely be entirely ignored.