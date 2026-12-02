# v2 upgrade report: what was done, what was measured, what is still on you

## Done and tested (all of it ran in a real headless Chromium + ffmpeg)
- Full pipeline run end to end: render.py -> frames -> voice polish + effects + bed -> mastered mp4 (h264/aac, 30 fps, true peak -1 dB).
- 32 scenes, all drawn and checked on contact sheets; v1 story still renders unchanged on the v2 engine.
- 93 built-in icons + 6,597 pack icons (Lucide, Tabler outline, Tabler filled) drawn correctly (a path-joining bug that moved arrows and ticks was found and fixed).
- Sound: 51 sounds, 24 real recordings mapped and trimmed with cue-point anchors, loudness-matched; bed in 4 moods; mix balance measured.
- Search + catalog for icons, showcase project, audition tool for sounds, docs (SKILL.md, scene library, sound design, icons, style bible, changelog).

## Not possible for me (be aware)
1. **I cannot hear.** Sound balance was set by measurement (loudness, peaks, spectra, mix stems on a synthetic test voice), not by ear.
   Listen once on headphones and on a phone speaker. Knobs: `--sfx-gain`, `--bed-db`, `LOUD` and `ANCH` tables in `scripts/sfx.py`, `assets/sfx_map.json`.
2. **No composed music.** The bed is synthesized. A licensed music track (`--music`) is the single biggest quality jump left. See `assets/WANTED-SOUNDS.md`.
3. **Real recordings for ~20 sounds** are still synthesized (impact, glitch, count, scan, logo sting...). Same file lists the sounds and how to add them.
4. **Voice quality** depends on your recording or AI voice. The polish chain (EQ, compressor) helps; it cannot fix a bad take. Use a pop filter / quiet room; `--denoise` for noise.
5. **No 3D, no live footage, no photos of people, no mascot.** Everything is 2D vector/canvas. Screenshots and your own artwork work through the `image` scene. A mascot, hand-drawn illustrations or a motion-designed logo animation must be supplied as images (PNG/SVG) by you or a designer.
6. **Hinglish word timing** comes from speech timing, not true forced alignment (as in v1): always check the stills.
7. **Not run on your machine:** I tested on Linux. Windows/macOS should work (same Python/ffmpeg/Chromium), but `setup.py` (new: scipy) and the first Whisper run were not re-run here. Render time at full 1080x1920 was not measured; at 360x640 one worker made ~45 frames per second. Expect roughly 10 to 20 fps per worker at full size.
8. Tabler **brand logos** are other companies' marks: use them to refer to the product, not as decoration.

## Suggested v3 (for the next pack)
Real impact/logo/glitch/count recordings, 4 composed music beds, a designed animated TS logo reveal (Lottie/PNG sequence) for the outro, a mascot or illustrated characters,
a thumbnail generator (same look), subtitles export (.srt) and a Hindi-script (Devanagari) caption mode.
