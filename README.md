# Burst-style micro-looper

A browser slice-sequencer / micro-looper: it always listens, captures the last few seconds,
slices the loop at note onsets into up to 8 steps and plays them back as a sequence.

**Live:** https://dejancode.github.io/burst-looper/

- Sources: built-in demo, audio file, audio interface, or PC / browser-tab audio (screen-share audio).
- Controls: CLOCK, LENGTH, CHOPPA (slice sensitivity), MIX, SWING, HALF; CAPTURE, OVERDUB, SCRAMBLE,
  RESET ORDER, CLEAR; STOP/PLAY (keeps the loop); one power button turns audio on and off.
- DRY switch (L): LIVE IN (hear the input, OVERDUB possible) or LOOP (the captured loop repeats as the dry sound).
- DOWNLOAD (W): one loop cycle as two seamless 24-bit WAVs, -wet (the pattern) and -dry (input or captured loop).
- Tempo: CLOCK in seconds, BPM + beats per loop (TAP tempo), or MIDI clock in (Web MIDI: Start/Stop/Continue follow).
- Scale lock for PITCH; global filter (LP/BP/HP, cutoff, resonance); delay synced to the loop's beat with feedback.
- Per slice: attack, length, pitch, gate (legato above 100 %), velocity, nudge, ratchet, chance,
  start offset, tone (LP/HP), delay send, MUTATE (small random changes every loop), plus MUTE, SKIP, REV
  and GRAIN (pitch without speed change). The full cycle always stays CLOCK long.

Plain HTML + Web Audio (AudioWorklet), no dependencies. Works best in Chrome or Edge.
Independent project inspired by hardware micro-loopers; not affiliated with any pedal maker.
