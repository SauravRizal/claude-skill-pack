# techwithsaurav.ai Explainer (skill) v3

Topic or script in, finished 9:16 explainer out, in the Tech with Saurav style: dark premium canvas with glass panels and glow,
35 animated explainer scenes (v3: app UI, magnifier, keyboard), ~6,600 icons, word-by-word Hinglish captions, professional scene-synced sound design,
a music bed, a mid-video follow card with the TS logo and an outro CTA. Free and local: Whisper + headless Chromium + ffmpeg.

## Say this to Claude
- "Topic: UPI kaise kaam karta hai. Script likh do (Hinglish), main voice bana ke dunga."
- "Ye meri voice-over hai (voice.mp3) aur ye script. Episode 4, theme blue, tense music. Video bana do."
- "Is script pe techwithsaurav explainer banao."

## Folder
- `SKILL.md` the workflow Claude follows
- `references/` style-bible.md (look + rules), script-guide.md, scene-library.md (32 scenes), sound-design.md, icons.md
- `engine/` lib.js (core), fx.js (effects), icons.js + iconpack.js (icons), chrome.js (background, HUD, panels, captions, cards), scenes.js, player.js, page.html
- `scripts/` setup, prepare, align, render, presenter (green-screen cut-out, optional), mixer, sfx (sound engine), build_sfx_pack, build_iconpacks, icons (search), showcase, voice (optional AI voice)
- `assets/` brand (logo), fonts, iconpacks (Lucide + Tabler packs, index, **catalog.html**), sfx_raw (your recordings), sfx_custom (processed samples), sfx_map.json, CREDITS.md
- `templates/story-template.js`, `example/` (demo story + `showcase/`), `CHANGELOG.md`

## Try it without a voice-over
```
python scripts/setup.py
python scripts/showcase.py demo_scenes
python scripts/render.py demo_scenes --stills auto        # contact sheet of all scenes -> demo_scenes/stills/contact.png
python scripts/render.py demo_scenes --height 1280        # quick video with all sounds
```
Cloud demo with timings: see the old recipe in SKILL.md ("fake_transcript.json" in `example/`):
```
ffmpeg -f lavfi -i anullsrc=r=48000:cl=mono -t 56 -c:a pcm_s16le silent.wav
python scripts/prepare.py silent.wav --transcript-json example/fake_transcript.json --script example/script.txt --work demo --title "Cloud kya hota hai" --tag "CLOUD KYA HAI"
copy example\story.js demo\story.js        (macOS/Linux: cp example/story.js demo/story.js)
python scripts/render.py demo --height 1280
```
Browse icons: open `assets/iconpacks/catalog.html` (search, click to copy a name) or `python scripts/icons.py search cloud`.
Hear the sounds: `python scripts/sfx.py --audition sfx_preview`.

Fonts: Inter Tight, Inter, JetBrains Mono, Noto Sans Devanagari (SIL OFL). Icons: Lucide (ISC), Tabler (MIT). See `assets/CREDITS.md`.


## v4: Scene Forge
Visuals are no longer picked from a fixed shelf: every beat is designed from its own sentence out of motif layers (chat, ad, payment, form, stairs, secrets, block...). Read SKILL.md step 4, references/scene-forge.md and V4-REPORT.md. Check a story with `python scripts/audit.py WORK --strict` before rendering.
