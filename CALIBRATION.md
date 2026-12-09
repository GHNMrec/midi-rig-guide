# H4MIDI WC preset calibration

The app writes HxMIDI Tools preset files (`.hxp`). The file is JSON, but which array slot and bit belong to
which port and message type isn't documented. These single-change exports pin it down. After they're decoded,
the `HXP` table in `index.html` gets filled in and export is unlocked.

## Before you start
- Connect the H4MIDI WC to the PC over USB-C and open HxMIDI Tools (close Ableton so it can't hold the port).
- Pick a preset slot you can overwrite (for example **Preset 4**). HxMIDI Tools saves every change to the
  selected slot automatically. When you're done, **Load** your own preset back into it.
- Save every file into the same folder (the HxMIDI Tools folder, where Save puts them by default).

## Exports
For each row: **Clear router** and **Reset all filters** first, make the single change, then **Save** with
exactly that name (16 characters max).

| Save as | Page | Change |
|---|---|---|
| `CAL BLANK` | — | nothing (router cleared, no filters) |
| `CAL R IN1 OUT1` | Router | input MIDI In 1 → tick MIDI Out 1 |
| `CAL R IN1 OUT2` | Router | input MIDI In 1 → tick MIDI Out 2 |
| `CAL R IN2 OUT2` | Router | input MIDI In 2 → tick MIDI Out 2 |
| `CAL R USB1 OUT1` | Router | input USB-C Virtual 1 (from computer) → tick MIDI Out 1 |
| `CAL R HOST1 OUT1` | Router | input USB-A Host 1 → tick MIDI Out 1 |
| `CAL R IN1 USB1` | Router | input MIDI In 1 → tick USB-C Virtual 1 (to computer) |
| `CAL R IN1 HOST1` | Router | input MIDI In 1 → tick USB-A Host 1 |
| `CAL F IN1 CLOCK` | Filter | Input: MIDI In 1, select only **Clock** |
| `CAL F IN1 START` | Filter | Input: MIDI In 1, only **Start** |
| `CAL F IN1 CONT` | Filter | Input: MIDI In 1, only **Continue** |
| `CAL F IN1 STOP` | Filter | Input: MIDI In 1, only **Stop** |
| `CAL F IN1 SPP` | Filter | Input: MIDI In 1, only **Song Position** |
| `CAL F IN1 CH1` | Filter | Input: MIDI In 1, only channel **1** |
| `CAL F IN1 CH16` | Filter | Input: MIDI In 1, only channel **16** |
| `CAL F IN2 CH1` | Filter | Input: MIDI In 2, only channel 1 |
| `CAL F USB1 CH1` | Filter | Input: USB-C Virtual 1, only channel 1 |
| `CAL F HOST1 CH1` | Filter | Input: USB-A Host 1, only channel 1 |
| `CAL F OUT1 CH1` | Filter | Output: MIDI Out 1, only channel 1 |
| `CAL F OUT2 CH1` | Filter | Output: MIDI Out 2, only channel 1 |
| `CAL F OUT1 CLOCK` | Filter | Output: MIDI Out 1, only Clock |
| `CAL F USB1O CH1` | Filter | Output: USB-C Virtual 1, only channel 1 |
| `CAL F HOST1O CH1` | Filter | Output: USB-A Host 1, only channel 1 |

If a port isn't listed under that exact name in your version, use the closest one and note what you picked.
Keep these files out of the repo: they contain the unit's serial number.
