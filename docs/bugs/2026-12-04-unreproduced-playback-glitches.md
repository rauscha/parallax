# Unreproduced playback glitches — 2026-12-04

Andrew hit two playback glitches on the live site, on one machine, in one session. Neither
could be reproduced, and the hunt was dropped by choice. This file records what was seen, what
was tested, and what was ruled out, so a recurrence can start from here rather than from zero.

**Status: open, not reproduced, no fix applied.** No code was changed.

---

## Glitch 1 — cleared melody kept playing ("ghost loop")

### What was seen
- A short melody line (not an arpeggio) was entered and played. Andrew then cleared it and
  entered a single new note, **D2 (MIDI 38) on beat 1, 6 sixteenths long**.
- The footer count read **1 note**, and the exported MIDI held **exactly one note**: decoded
  by hand, D2 at tick 0, duration 720 ticks at 480 PPQ, tempo 120 BPM. The stored melody was
  clean.
- Playback still sounded **6 notes of the old melody line** after the D2, every loop.
- **Reloading the page cleared it.** Since then it can't be reproduced.

### What happened before it (from memory, order approximate)
Played the melody on Braids → switched to Plaits and played it again → switched instruments
again (from which one is unknown) → used the **Show me** buttons on the original melody →
**changed key**, and the grid flipped from sharps to flats → **exported** the old melody
(MIDI and/or audio, unknown) → cleared the melody → entered the new D2. The Plaits Chiptune
arpeggiator had been used on the same machine the day before.

### Conclusion so far
The melody data was clean (the count and the export agree), and a reload fixed it. So the
extra notes came from **runtime playback state**, most likely an orphaned `Tone.Part` or
scheduled events that `rebuild()` in `src/sequencer/part.ts` failed to tear down. This is
inferred, not observed.

### Ruled out (verified)
| Hypothesis | How it was ruled out |
|---|---|
| Notes hidden off the grid (outside the octave window, or out of key under In Key) | The note count read 1 and the export held 1 note. Hidden notes would have been counted and exported. |
| Plaits Chiptune arpeggiator | It advances one step per strike (`dsp/vendor/plaits/dsp/engine2/chiptune_engine.cc`), so one note can't make 6. Andrew also confirmed it was a melody line, not an arp. |
| A key change leaving notes behind | The count and the export show the store held only D2. The grid's remap (`GridEditor.svelte:37-72`) rewrites the store, it doesn't hide anything. |
| Show me / knob audition replaying the melody | Both trigger only the demo note (MIDI 60) and never touch the melody or the transport (`src/state/show-me.ts`, `src/state/audition.ts`). |
| Audio export creating a second loop | `src/audio/export-loop.ts` only stops, plays and pauses the existing transport. It creates no `Tone.Part`. |
| Another note scheduler in the code | `part.ts` is the only place that creates a `Tone.Part` or schedules transport events. |

### Reproduction attempts (headless Chromium + Vite dev server, all clean)
Each one logged every `noteOn` the engine received, with the transport position:
1. 8-note line → play → delete the notes one by one during playback (130 ms apart) → D2 only.
2. Same line → play → **Clear** → D2.
3. Play → Braids → Plaits → Rings mid-playback → key change → `pauseTransport()`/play (the
   export path) → Clear → D2.
4. Same as 3 with the **Grid mounted and In Key on**, so the key change actually remaps:
   Plaits → key C→F → Rings → key F→E♭ → pause/play → Clear → D2.

In every run, playback followed the store exactly on the next loop: only D2 played. No
`[part] teardown failed` / `build failed` error was logged.

### Not tried
- The real UI by click: engine picker, key picker, Show me button, MIDI/audio export buttons.
  The attempts drove the stores and functions directly.
- Undo after Clear, Surprise, MIDI import, preset/recent-sound load, Staff-view editing.
- Real timing: human-paced edits, a backgrounded tab (AudioContext suspend/resume), a long
  session.
- Whatever engine Andrew was on before the last switch, and the Chiptune model specifically.

### Suspect code if it recurs
- `src/sequencer/part.ts` `rebuild()`. If `activePart.stop()` throws, the `catch` still sets
  `activePart = null` without disposing it. A Part that throws during teardown would keep
  playing, unreachable. The same happens if `part.start(0)` throws after `new Tone.Part`.
- `GridEditor.svelte:56` writes `melodyStore.setKey("events", …)` from **inside** a
  melodyStore listener (the key-change remap). Nested writes can reach other subscribers
  out of order. In tests this didn't break `part.ts`, which dedupes on the events
  reference, but it's the most unusual store write in the app.

### If it happens again, before reloading
1. Open DevTools → Console and look for `[part]` errors.
2. Press **Stop**. Do the ghost notes stop too?
3. Check for a second Parallax tab or installed-app window.
4. Press **Share** and save the link. It encodes engine, model, knobs and melody.

---

## Glitch 2 — first note of the loop silent on a Plaits 6-Op FM model

### What was seen
- Plaits engine, one of the **6-Op FM** models (bank unknown).
- Melody: a **C, quarter note, on beat 1 of bar 1** (called "C1"), plus a **C a step higher
  on the last 16th of bar 4** ("C2"). Octaves as read off the Grid, whose labels show no
  octave number and whose lowest window is C2–C4, so the real pitches may be an octave higher.
- The beat-1 note **would not sound**, repeatedly. Andrew's studio monitors reproduce a 33 Hz
  sine, so the speakers are ruled out.
- Later it could not be recreated.

### What was tested
- `expand()` (`src/sequencer/part-expand.ts`) wraps the last-step note's off to step 0, so it
  lands at the **same instant** as the beat-1 note's on. The headless run logged the order:
  `on 24`, then `off 36` with `activeMidi = 24`. The mono engines ignore an off for a note
  other than the one sounding (`if (activeMidi !== null && activeMidi !== midi) return` in
  all four engines), so the wrap doesn't cut the new note.
- Output level measured on **all four engines with default sounds**: the beat-1 note is
  audible every loop. Controls on Braids and Plaits: 250 ms into bar 1, combined ≈ 0.11 RMS,
  beat-1 note alone ≈ 0.13–0.16, last-step note alone ≈ 0.00–0.03. The level is the
  beat-1 note's, not a tail.

### Not tried
- **The 6-Op FM models themselves.** All tests used each engine's default model.

### Plausible causes (unverified)
- **DX7 keyboard level scaling.** Many DX7 presets turn operator output down sharply below a
  break point, so a very low note can be near-silent on some voices while higher notes play.
  This would be model- and preset-specific and would vanish on another preset. That fits the
  report, but it hasn't been checked against the Plaits 6-op code.
- **Re-trigger 125 ms after the previous strike.** The 6-op engine is two-voice and runs
  its own envelopes. A strike arriving one 16th after the previous one might be voice-stolen
  or land mid-envelope. Untested.

### If it happens again
Press **Share** and save the link. Note the model (6OPA/B/C) and preset. Check whether the
oscilloscope moves on beat 1, and whether the same note plays an octave up.
