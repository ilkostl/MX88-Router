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
