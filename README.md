# Scoresmith: Sheet Music to Chiptune

*Formerly PolyChip Maestro. Now also includes the old Scoresmith app (minus its paid Claude API).*

Turn a photo, scan or PDF of printed sheet music into chiptune audio, MIDI, WAV and ABC notation.

Two free readers, both running on your own device:

- **Built-in reader (default):** plain code, no AI, no API key, nothing uploaded. Works on any phone or computer, offline.
- **Accurate mode (optional):** sends each line of music to [rokot-omr-2b](https://huggingface.co/rokotmidi/rokot-omr-2b), a free model built only for reading sheet music, running in [LM Studio](https://lmstudio.ai) on your own computer. Much better on busy pages. Its licence (CC BY-NC 4.0) is for non-commercial use.

### Accurate mode setup (one time)
1. Install LM Studio (free).
2. In Discover, search `rokotmidi/rokot-omr-2b` and download the Q8_0 build (about 2.6 GB including its vision part).
3. In the Developer tab, load the model, switch on **Enable CORS**, and press **Start Server**.
4. In Scoresmith pick *Accurate mode* under READER and press **TEST CONNECTION**. Allow local-network access if the browser asks.

The built-in reader still finds the staves; accurate mode crops each system, asks the model for ABC, and joins the lines into one tune. Fix anything in the ABC box.

## How it works
1. **Prep:** optional corner-drag perspective fix, lighting flattening (shadows/gradients), threshold, deskew, resample to a standard staff size.
2. **Staves:** finds 5-line staves strip by strip, so it handles tilted or curved photos, then removes the staff and ledger lines.
3. **Symbols:** filled and hollow noteheads, stems, beams and flags (rhythm), augmentation dots, sharps, flats and naturals, rests, barlines, treble/bass/alto clefs and the key signature.
4. **Rules:** staff position → pitch, symbols → durations, piano grand staff → two voices, time signature inferred from bar lengths.
5. **Fix:** every detected note is drawn over the page. Tap one to change pitch, accidental or length, delete it, or add notes and barlines. Undo is available.
6. **Play/export:** square/triangle/saw/sine/pulse synth with reverb and live note highlighting, MIDI (one track per voice), WAV, recording, ABC.

## Works best with
Printed (not handwritten) music, one or two staves per system: lead sheets, hymns, melodies, simple piano. Use a sharp, evenly lit photo or a PDF.

## Known limits
Tuplets, ties, slurs, repeats, grace notes, lyrics and multiple voices on one staff are not read. Fix those by hand in the editor or the ABC box.
