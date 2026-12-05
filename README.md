# PolyChip Maestro: Sheet Music to Chiptune

Turn a photo, scan or PDF of printed sheet music into chiptune audio, MIDI, WAV and ABC notation.

**v10 reads music with plain code. It uses no AI and no API key, and nothing is uploaded.** Everything runs in your browser on your own device.

## How it works
1. **Prep:** optional corner-drag perspective fix, lighting flattening (shadows/gradients), threshold, deskew, resample to a standard staff size.
2. **Staves:** finds 5-line staves strip by strip, so it handles tilted or curved photos, then removes the staff and ledger lines.
3. **Symbols:** filled and hollow noteheads, stems, beams and flags (rhythm), augmentation dots, sharps, flats and naturals, rests, barlines, treble/bass/alto clefs and the key signature.
4. **Rules:** staff position → pitch, symbols → durations, piano grand staff → two voices, time signature inferred from bar lengths.
5. **Fix:** every detected note is drawn over the page. Tap one to change pitch, accidental or length, delete it, or add notes and barlines. Undo is available.
6. **Play/export:** square/triangle/saw/sine/pulse synth with live note highlighting, MIDI (one track per voice), WAV, recording, ABC.

## Works best with
Printed (not handwritten) music, one or two staves per system: lead sheets, hymns, melodies, simple piano. Use a sharp, evenly lit photo or a PDF.

## Known limits
Tuplets, ties, slurs, repeats, grace notes, lyrics and multiple voices on one staff are not read. Fix those by hand in the editor or the ABC box.
