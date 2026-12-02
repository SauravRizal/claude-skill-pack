# Changelog

## v4
- `look: 'saas'` bright SaaS look (engine/saas.js) + `cluster` motif; theme colours in TWS.forge.th; audit.py is look-aware.
- Scene Forge: bespoke visuals built per beat from motif layers (see V4-REPORT.md, references/scene-forge.md); audit.py quality monitor; rough_align.py / prepare.py --rough; two new examples (example/forge, example/forge-scam). Follow card, outro, sound design, captions unchanged.

- Concept card: rebuilt as a SaaS-style glass card (live dot header, logo on a soft halo, wordmark, tagline, divider, typed concept badge, progress hairline). The old scanner frame that swept across the logo is gone.
- Logo mark: `assets/brand/ts-mark.png` now has a transparent background (the old file had an opaque near-black box that showed behind the logo on the concept card). The old file is kept as `ts-mark.original.png`.
- Captions: highlighted key-word boxes no longer touch the neighbouring letters (clear zone on both sides of a box, smaller box padding, gentler pop overshoot); normal word gaps are a little wider; line width is measured with the new gaps so long lines shrink instead of overflowing.
- `callout` scene: the icon tile now sits fully inside the card instead of straddling its top border; text is re-balanced below it.
- New: auto brand logos. Put logo files in the work folder, list them in story.js (`STORY.images = { apple: 'logos/apple.png' }`, optional `STORY.brandAlias = { icloud: 'apple' }`) and a white logo tile pops in above the caption when the voice says the brand word. No logo files are bundled; brand logos are not included in this package.
- `prepare.py --transcript-json FILE` already skips Whisper (useful on machines that cannot download the model): the file needs `{language, duration, words:[{i,w,s,e,p}]}`.

## v3 (this edition)
- Captions: white spoken words, key words in a brand-blue outlined box with corner dots (the reference's highlight look, in the channel's own blue), spring-in on the spoken word.
- HUD: symmetric chip padding (the v2 chip had 12 px on the logo side and about 32 px on the text side); chip and tag share one height; the EP chip is OFF by default (`--ep N` only if wanted).
- Script: Hinglish only (no English block).
- Presenter: `prepare.py --presenter CLIP.mp4` keys a green-screen clip (per-frame colour distance + despill) into a ProRes 4444 alpha cut-out; `render.py` overlays it bottom centre, lifts the caption line, hides the watermark, and steps aside for the follow card and the outro. `--no-presenter` turns it off.
- Scenes: `appnav` (tab bar with a gliding underline and status rows), `loupe` (magnifier zooms into a card), `keys` (keyboard types a word). 35 scenes in total; showcase now 41 beats and sets its outro point from the beat count.
- Fixed: showcase outro/follow times were hard-coded.

# Changelog

## 2.0.0
**Look**
- New "chrome": layered background (orbs, grid, bokeh, vignette, grain), glass panels with HUD brackets, gradient type, glow, progress line in the HUD, richer captions (band, word pop, underline sweep), scanner-style concept card, ripple/burst follow card, rays + orbit ring outro.
- Camera push-in and 4 entrance styles per beat, light-streak transitions.
- 32 scenes (13 rebuilt bigger and richer, 19 new, incl. `image` for your own screenshots/photos): hook, stats, kpi, barchart, donut, funnel, table, race, network, layers, steps, timeline, reveal, browser, code, notify, shield, callout...
- Icons: 93 built-in tiles-ready line icons + ~6,600 from Lucide / Tabler outline / Tabler filled (incl. brand logos), searchable (`scripts/icons.py`) with a visual catalog.
**Sound**
- New synthesis engine (scipy): 51 sounds, stereo, reverb, 3 humanized variants each, loudness-matched.
- 24 real recordings integrated (pop, click, whoosh, riser, ding, notify, typing, stamp, error...) with cue-point anchors; build pipeline `build_sfx_pack.py`.
- Automatic scene-synced sound plans, risers that build to the cue, 4 music-bed moods (tech, calm, bright, tense), voice polish, ducking, loudness maximiser to -14 LUFS.
**Tooling**
- `render.py`: `--bed`, `--bed-db`, `--no-polish`, `--denoise`, `--sfx-pack`; `TWS_CHROMIUM` env var for a custom browser. `showcase.py` previews every scene. `setup.py` also installs scipy.
- v1 stories keep working (local `S` helper, old sound names such as `drop`).

## 1.0.0
First version: dark canvas, HUD, 13 scenes, 23 icons, simple synthesized effects.
