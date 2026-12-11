# MX88 Router

A browser-based MIDI layer router for the Yamaha MX88, using Web MIDI.

- Listens to channel 1 from the keyboard and copies it to channels 3–8
- Eight volume faders (channels 1–8), mute buttons with LEDs on 3–8, panic button
- No hanging notes: muted layers still get note-offs and sustain release
- Tone (filter cutoff) per layer, master low/high EQ
- Reads each part's volume back from the keyboard on connect and bank change
- MIDI Learn for hardware controllers such as the Behringer X-Touch Mini

Open `index.html` in Google Chrome or Edge (desktop or Android), or in an iPad browser that adds Web MIDI.
Allow MIDI and SysEx when the browser asks.

## Versions

The main page (`index.html`) is the live version (now the same as `v24.html`; the previous main page is kept as `main-before-v24.html`). Earlier and newer builds sit next to it, so you can open any of them by adding the file name to the end of the page address, e.g. `.../v7.html`.

| File | What it is |
|---|---|
| `v1.html` | First version: 8 fixed strips, channel 1 copied to 3–8, MIDI Learn |
| `v2.html` | 16 identical strips with mute/solo, names, channel select, show/hide, presets with export/import |
| `v3.html` | Per-strip In/Out channels (None/Omni), performance selector, strip colours, several controllers |
| `v4.html` | New layout: performance, strips and Panic on top; EQ, ports, Learn and presets below |
| `v5.html` | Transpose per strip (and Note Shift for keyboard-played strips), slanted red display, signature |
| `v6.html` | X-Touch feedback fix (same as the live page on 4 Dec 2026) |
| `v7.html` | Title "YAMAHA MX ROUTER", lit Mute button stays bright on a dimmed strip, X-Touch button lights restored after release, muted strips gently dimmed |
| `v8.html` | v7 plus a level meter beside each fader (green, yellow, red; shows playing activity, not audio), fader and meter centred together |
| `v9.html` | v8 with 40 thin horizontal LED bars, wider and softer; fader and meter set slightly left of centre |
| `v10.html` | v8 with a smooth, narrow blue glow behind each fader instead of LEDs; fader back in the centre |
| `v9.1.html` | v9 with the original bar width, fader centred under its value, slightly bluer green |
| `v10.1.html` | v10 with the glow in green again, a touch bluer than v8's green |
| `v11.html` | Built on v10.1. Each strip gets a Settings pop-up (In, Out, Bank MSB, Bank LSB, Program, Transpose) that can load a sound into the keyboard part. Tone becomes a knob. 5-band Master EQ gain knobs (default 100 Hz, 250 Hz, 800 Hz, 3.2 kHz and 9 kHz; tap a frequency to pick another step) (shelves on Low and High, Q 0.8 boost / 1.2 cut on the mids), saved in presets, readable from the keyboard and MIDI-learnable. EQ, Presets and MIDI Learn share one row. Hidden strips get no MIDI at all |
| `v12.html` | Built on v11. Pan knob on every strip, v9.1 LED meters, MIDI Learn labels beside the values, tighter layout. Reverb and Chorus send per part in Settings; REV and CHO return knobs, Default and Load from MX in the EQ box. An EQ knob changes only its gain until you press Default, pick a frequency or load a preset. Changing performance reads the ticked groups (Volumes, Pan, Tone, Reverb & Chorus, EQ, Sounds, Transpose) and sends nothing; each unticked group has Read now |
| `v13.html` | v12 plus an MX instrument list in each strip's Settings: all 1,106 voices and 61 drum kits from the MX Data List, grouped by category. Picking one fills Bank MSB, LSB and Program and loads it; "None" keeps the number boxes for any MIDI instrument. Typed or read numbers show the matching MX sound |
| `v14.html` | v13 plus: the keyboard's own port can be a MIDI Learn controller (mod wheel, pitch bend, Assign knobs; linked controls no longer reach the layers). "Router controls parts 1 and 2" box turns Local Control off (PANIC turns it back on). "Use performance's data" now puts back the performance's own sound, pan and effect sends. MX instrument list in a pop-up with groups that open and close, search and a thick scroll bar. EQ curve pop-up with five draggable points |
| `v15.html` | v14 plus: "Load from Kbd" (was "Load from MX") puts back the keyboard's own EQ for the performance. Before the router first changes the EQ it keeps a copy of all five bands (gain, frequency, Q, shape); with no copy (after a page reload) the performance is reloaded on the keyboard. Strips sit straight on the background, lined up with the boxes above and below. Performance label centred |
| `v16.html` | v15 plus: thinner edge around the page (4 px top, 5 px sides, 12 px bottom; nothing taller, more of the page shows). Fixed 7 px gaps between strips; a strip is never wider than when 8 are shown, so fewer strips line up on the left and more than 8 shrink to fill the width. No sideways wobble on the iPad when everything fits; the strips still scroll sideways when they don't |
| `v17.html` | v16 plus: the page starts 20 px from the top (clear of the iPad's top edge and the browser's full-screen button in full screen; more if the iPad reports a bigger safe area). No stretchy bounce when the page is already at its top or bottom; lists in pop-ups still scroll |
| `v18.html` | v17 plus: new layout. Top box: performance number, presets, MIDI Learn and PANIC, with divider lines. Bottom row: EQ, then the two rows of 16 part buttons ("SHOW PARTS", "KBD PLAYS"), away from the iPad's top edge. 5 px edge on top and both sides, 12 px at the bottom. 6 px gaps between strips |
| `v19.html` | v18 plus: 20 px of space above the top box again (Save and Save as… work in full screen). Top box 10 px taller: tops of preset name, Save, Save as…, MIDI Learn and the title level, bottoms of all buttons level. PERFORMANCE NUMBER in the same type as PRESET, centred over the display and level with PRESET. Divider after MIDI Learn. The preset name blinks 3 times instead of a "Saved" message |
| `v20.html` | v19 plus: top row 2 px up and bottom row 2 px down (same box height). Preset buttons 9 px apart across and down; the preset name is as long as Rename + Delete. Red display back to full height; PERFORMANCE NUMBER 2 px higher for a clear gap above it |
| `v21.html` | v20 plus a new EQ curve window: white curve and fill, a dB scale on both sides, and GAIN and FREQUENCY knobs in each band box (drag up or down, double-tap to reset; they move the same EQ as the other controls and send the same MIDI). The window opens 10% smaller; drag its corner handle to make it 75% to 125% of that. It always opens at the normal size |
| `v22.html` | v21 plus one small fix: in a strip's Settings window, the Transpose number is now centred in its field (the browser's arrow no longer pushes it to the left). Nothing else changed |
| `v23.html` | v22 plus: the whole page sits 8 px lower (28 px from the top) so MIDI Learn and the other top buttons are easier to hit. EQ curve window: the curve screen is wider, so the dB numbers line up with the outer edges of the LOW and HIGH boxes, and taller in proportion; the "Master EQ" title line is 6 px higher. Nothing else changed |
| `v24.html` | v23 plus: the EQ curve screen is taller (top edge up so the "Master EQ" line sits halfway between the window edge and the screen; bottom edge and frequency numbers about where they were; the extra height goes to the +12 to -12 dB range, the empty margins keep their size). The window opens halfway between its old default and its minimum width; the 75% to 125% range is unchanged |

All versions share the same saved presets and MIDI Learn links in the browser.
