# MIDI Rig Guide

A single-page phone app for a dawless MIDI rig built around a Nome II clock, a CME H4MIDI WC router and a Quadra Thru:
- animated patchbay
- channel-collision checks
- CC reference
- gear editor

## Session, scenes and H4 presets
- **Session** (top of the Patch tab) is a one-glance summary of mode, clock, who plays whom with channels, and gear,
  plus tempo and Start. Tap a line to edit it in the sections below: Mode, Gear in this session, Clock and Who plays
  whom.
- **Who plays whom:** pick the players (gear that sends notes), then narrow which players each machine hears. The H4
  preset sets the matching router links. Gear sharing one Quadra Thru output hears every player chosen for any of
  them, and the player riding the clock cable can't be left out; the app warns about both.
- **Scenes** save the whole session: mode, clock, players, who plays whom, active gear, channels, BPM and the audio
  patch.
- **Print mode** plays an Ableton arrangement through the hardware (Ableton leads the clock through the Nome II; the
  Syntakt can still run its patterns). The **Audio** section plans each instrument output → Mackie channel → return
  (channel insert as a direct out, an aux send, or mix only) → UMC1820 input → Ableton track, with stereo pairs on
  odd/even inputs. The Mackie Tape Out feeds the DR-05X in the same pass. Default instrument outputs are a starting
  point: check them against your units and edit them in Gear.
- **H4 preset ⇩** exports the current rig or scene as an HxMIDI Tools preset (`.hxp`). On iPhone the share sheet opens:
  1. Save the file into the HxMIDI Tools folder. iPhone exports have no file extension, matching what HxMIDI Tools
     on iOS saves; it fails to load `.hxp` files with "ProductID not found". Use a preset saved by the iPhone app as
     the template.
  2. In HxMIDI Tools, pick a preset slot and tap Load.
  3. Switch slots on stage with the H4 button or a MIDI message.
- **Gear › H4MIDI preset template:** load one `.hxp` saved from your unit, so exports keep its exact header, mappers
  and preset-switch settings.
- The file format was decoded and checked against a real H4MIDI WC; see [CALIBRATION.md](CALIBRATION.md).
- Loading a preset replaces that slot's router, filters and mappers. HxMIDI Tools can't filter Continue, so keep
  Transport Send off on clock slaves such as the Syntakt.

## Files
- `index.html`: the whole app (HTML, CSS, JS). Data stays in `localStorage`.
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: home-screen install and offline use. Bump `VERSION` in `sw.js` when you ship changes.

## Run locally
```
python -m http.server 8000
```
Then open http://localhost:8000.
