# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

Installed from Safari as a Home Screen web app on iPhone (standalone, offline). It's hosted on GitHub Pages at
https://ghnmrec.github.io/midi-rig-guide/.

## Users
The primary user is the owner: a dawless hardware musician running one specific rig. The rig is a Nome II clock,
Syntakt, RD-9, opsix mkII, Typhon and SY01, with a CME H4MIDI WC router, a Quadra Thru and a UMC1820. The rig is used
to jam, record and play live.

Later audience: other dawless musicians who set the app up for their own gear. The app is built around the owner's
rig first. Nothing should be hard-wired so tightly that another rig can't be entered under Gear.

## Product Purpose
The app makes a hardware MIDI rig legible and switchable from a phone. It shows how the gear connects (patchbay),
which device listens on which channel, who sends clock, and which CCs each machine answers to. It saves whole rig
setups as scenes. For each scene it generates a CME H4MIDI WC routing preset for HxMIDI Tools, so routing changes
without re-entering settings by hand.

Success means the owner can prepare scenes at home and walk on stage confident the routing, channels and clock are
right. Between songs, the answer is one glance away.

## Positioning
HxMIDI Tools configures the router, and gear manuals document single devices. Neither knows the whole rig. This app
reasons about the full topology: the clock master, sequencers merged into the router, channel collisions and clock
loops. It then writes the router preset that implements that reasoning.

## Operating Context
- **Two moments:**
  - Prep at home: build scenes, edit gear, export presets.
  - On stage or at a jam: glance to check routing and channels, switch H4 slots.
- **On stage:** dim room or stage lighting. Hands are often busy with cables or knobs, so the phone is used one-handed.
- **Preset round-trip:** the app exports an extensionless preset file, it goes through the share sheet to Files into
  the HxMIDI Tools folder, and the user loads it into an H4 slot in HxMIDI Tools on iOS. On stage, slots are switched
  with the H4 button or a MIDI message.
- **Offline:** the app must work with no network once installed.

## Capabilities and Constraints
- **Delivery:** a single-file app (`index.html`) with a manifest and a service worker. No build step and no server or
  network calls. State lives in `localStorage` and can be exported or imported as JSON.
- **Tabs:**
  - Patch: scenes, session objective (Jam / Record / Hybrid), clock master, sequencers, signal monitor, patchbay,
    routing rules.
  - Channels.
  - CCs.
  - Gear.
- **iOS Safari:** no Web MIDI, so the app can't talk to the H4 directly. HxMIDI Tools is the bridge.
- **H4 preset format:** decoded and verified on the unit (see `CALIBRATION.md`).
  - Preset names are 16 ASCII characters or fewer.
  - HxMIDI Tools on iOS only loads files with no extension.
  - Continue can't be filtered.
- **Privacy:** the unit's serial and preset files must never enter the public repo.
- **Terms:** scene, clock master, sequencer, router, H4 slot, template, IN 1/2, OUT 1/2, USB-C, host port.

## Brand Commitments
The product name is "MIDI Rig Guide" (short name "MIDI Rig"). The existing icon shows three jacks with amber and cyan
cables.

## Evidence on Hand
- The owner's real rig and device data are in the app's default state.
- The owner's real HxMIDI Tools presets are kept outside the repo.
- There are no users, testimonials or adoption figures beyond the owner. Don't invent any.

## Product Principles
1. **One glance on stage.** The answer to "what's routed where / who's on which channel / who's clock" must be
   readable in seconds, in the dark, one-handed.
2. **Trust over cleverness.** The generated preset must do exactly what the app shows. Anything not verified on real
   hardware is flagged, not implied.
3. **Prep is where depth lives.** Editing and detail belong to the home moment. The stage moment gets the summary.
4. **The owner's rig first, other rigs possible.** Defaults fit this rig. Gear stays editable so others can adopt it.
5. **Works without the internet.** Nothing on the stage path may depend on a connection.

## Accessibility & Inclusion
- Readable in low light without glare. Contrast must hold on a dimmed screen.
- Touch targets sized for one-handed, imprecise taps (at least 44 pt). No hover-only affordances.
- Respect iPhone safe areas and the standalone Home Screen display.
