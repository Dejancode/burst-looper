# Burst-style micro-looper

A browser slice-sequencer / micro-looper: it always listens, captures the last few seconds,
slices the loop at note onsets into up to 8 steps and plays them back as a sequence.

**Live:** https://dejancode.github.io/burst-looper/

- Sources: built-in demo, audio file, audio interface, or PC / browser-tab audio (screen-share audio).
- Controls: CLOCK, LENGTH, CHOPPA (slice sensitivity), MIX, HALF; CAPTURE, OVERDUB, SCRAMBLE,
  RESET ORDER, CLEAR, KILL.
- Per-slice attack, length, pitch and gap.

Plain HTML + Web Audio (AudioWorklet), no dependencies. Works best in Chrome or Edge.
Independent project inspired by hardware micro-loopers; not affiliated with any pedal maker.
