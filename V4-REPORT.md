# v4 report: Scene Forge (visuals designed from the script)

## What changed
- **Scene Forge** (`engine/forge.js`, `forge-motifs.js`, `forge-motifs2.js`): a beat is now a composition of layers (chat, device, call, notification, ad, rating, receipt, form, tasks, profile, screenshot, coin flow, stairs, rules, secrets, block, flip, group, headline, counter, stamp/ring/arrow/flash/note + any library scene as a layer) with its own layout, mood and sound plan. Content is passed in from the script, so nothing can show text from an old demo.
- **Workflow**: SKILL.md step 4 is now "design every beat from its sentence" with a written visual brief per beat; library scenes are a fallback (aim: 70 percent or more bespoke). `references/scene-forge.md` has the motif table, the sentence-to-scene method and how to add a motif.
- **`scripts/audit.py`**: the quality monitor (leftover demo text, caption-zone intrusion, text that does not fit, repeated compositions, thin stage, missing sound, no follow card).
- **`scripts/rough_align.py` / `prepare.py --rough`**: caption timing from the pauses in the voice-over when Whisper is not available.
- **Two looks**: the default dark HUD look and a new bright **SaaS motion-graphic look** (`STORY.look = 'saas'`, `engine/saas.js`): light canvas with drifting colour blobs and dot grid, white soft-shadow cards, gradient accents, marker-style caption highlights, white follow card and outro, new `cluster` motif (floating cards and chips). All motifs read their colours from `TWS.forge.th`, so any new look works with every motif.
- **Unchanged on purpose**: the mid-video follow card, the outro, all sound design and the music bed, the captions, the HUD, the presenter, the 35 library scenes.
- Small engine fixes: `orange` tone, `render.py` already supports `TWS_CHROMIUM`.

## Measured here (headless Chromium + ffmpeg, Linux, 1 CPU)
- Demo: 23 beats (22 forge, 1 concept card), 2 minutes, 1080x1920 at about 10 frames per second on one core (about 6 minutes).
- `audit.py --strict` passes on the demo (no blockers). Stills were viewed beat by beat; several layout problems were found that way and fixed (clipped label, stamp over text, empty stage, tiny screenshot).

## Not checked by me
- **Sound** is built by measurement, not by ear. Listen once and use `--sfx-gain` / `--bed-db`.
- Caption timing in the demo comes from `--rough` (pause-based), not Whisper: sentence starts are exact, single words can be about 0.3 s off.
- Fonts come from `assets/fonts`; Hindi script (Devanagari) text was not part of the demo.
- The illustrative names, amounts and UI words inside the scenes are invented decoration (a sample student, a sample UPI ID, a sample member count).

## Still on you
- Listen to the mix; check the final video once on a phone.
- The channel claims in the script (that scammers' payouts can be collected safely, what happens to your UPI ID) are the script's, not verified here.
