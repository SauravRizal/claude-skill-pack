# v3 report: what changed, what was measured, what is still on you

## Changed in v3
- **Captions** match the reference's word-by-word look with the channel's blue: spoken words white, upcoming words dim, key words (numbers, ₹, %, and the HL list) in an outlined box with corner dots that springs in when spoken.
- **HUD** is symmetric; the EP chip is off unless an episode number is given (prepare.py `--ep`, the default is now none).
- **Script** is Hinglish only.
- **Presenter** (replaces the cartoon avatar in the reference): your green-screen clip is keyed to a cut-out and overlaid bottom centre. It steps aside during the follow card and the outro so the CTA stays clean.
- **New motion scenes**: `appnav` (GitHub-style app window, gliding tab underline, rolling status rows), `loupe` (magnifier zoom), `keys` (keyboard typing). 35 scenes in total.

## Measured here (headless Chromium + ffmpeg, Linux)
- Showcase renders 41 beats with no warnings; the outro point is computed from the beat count.
- End-to-end test (56 s voice, transcript from the bundled demo, captions, presenter): 720x1280 render completes in about 110 s; the presenter overlay and the caption box were checked on frames 12 s and 44 s; the follow card and outro frames stayed clean.
- Presenter keying: 559 frames of the supplied green-screen clip keyed in about 60 s at 960 px height, edges checked on a preview frame.

## Not checked by me
- **Sound** is set by measurement, not by ear. Listen once.
- Voice-over transcription (faster-whisper) was not installed in this session, so the transcript path used the bundled demo transcript.
- Full 1080x1920 render time was not measured on a laptop.
- Keying tolerance (`--tol 70 --soft 50`) was tuned for one clip with a bright green background. Other green screens may need `--tol` and `--key R,G,B`.

## Copyright and style
- Nothing from the reference videos is in the package: no footage, no cartoon mascot, no other creator's name or text, no reference-style logos.
- The presenter is only ever a clip the user supplies for their own channel.

## Still on you
- Listen to the mix; set `--sfx-gain` and `--bed-db` if needed.
- Real music and real impact/glitch recordings remain the biggest upgrade (see assets/WANTED-SOUNDS.md).
