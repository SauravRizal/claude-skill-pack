---
name: techwithsaurav-explainer
description: Make a faceless 9:16 tech explainer video for the techwithsaurav.ai channel from a topic or a script (v4). Every beat gets a bespoke visual designed from that sentence's own words by the Scene Forge (chat screens, ads, payment cards, forms, task lists, coin flows, verdict stamps, device mockups built from motif layers) instead of a stored template; 35 ready-made library scenes remain as fallback. Dark premium glass-and-glow graphics, ~6,600 icons, word-by-word Hinglish captions with brand-blue key-word boxes, scene-synced sound design, a music bed, an optional green-screen presenter in place of the avatar, a mid-video follow card with the TS logo and an outro CTA. Use when the user gives a topic, a script or a voice-over and wants a Tech with Saurav explainer, reel or short.
---

# techwithsaurav.ai Explainer

Turns a topic or script into a finished vertical explainer (1080x1920, 30 fps) in the Tech with Saurav look:
near-black canvas with drifting colour glow, glass panels, small mono HUD chips and a progress line, one clean animated visual per idea
(with slow camera push-ins and light-streak cuts), big Hinglish captions that light up word by word, professional sound design that is
synced to the animation, a quiet music bed, the TS logo in the middle of the video and in the outro.
Everything runs on the user's computer and is free: Whisper (voice timing), headless Chromium (draws the frames), ffmpeg.

`SKILL` below is this skill's folder (the one containing this file). Typical places: `~/.claude/skills/techwithsaurav-explainer`
or `.claude/skills/techwithsaurav-explainer` in a project. Run scripts with the user's Python (`python` on Windows,
`python3` on macOS/Linux) and quote paths. Every script prints JSON or a short report; read it before the next step.

The style was studied from three reference videos (look, motion, caption style, sound feel only). Never copy their
brand, name, mascot, catchphrase or any of their on-screen text. Everything on screen is techwithsaurav.ai.

## 0. Setup (first time only)

```
python "SKILL/scripts/setup.py" --check
```
If something is missing run `python "SKILL/scripts/setup.py"` (installs faster-whisper, playwright, numpy, scipy, pillow and
the headless browser). ffmpeg is installed separately: the report prints the command for the user's OS. Ask before
installing anything system-wide.

## 1. What did the user give you?

- **Only a topic** -> write the script first (step 2), give it to the user in Hinglish only, and stop.
  They make the voice-over (own mic, any AI voice, or the optional `scripts/voice.py`) and come back with the audio.
- **A script, no voice** -> same: hand back the cleaned script, wait for the voice-over.
- **A voice-over (with or without the script)** -> go to step 3.

Ask only what is missing, in one go, with defaults in brackets: top-right tag [2 to 3 words from the
topic], theme colour [blue = brand; cyan, violet, gold, green, red also work], voice language [detect], presenter clip [none; only if the user wants their own green-screen clip in place of the avatar]. There is no episode chip by default (give an episode number only if they ask for one).
The channel is always **techwithsaurav.ai**, tagline **Technology Made Simple**, logo `SKILL/assets/brand/ts-logo.png`.

## 2. Write the script (when asked)

Read `SKILL/references/script-guide.md` first. Short version: 45 to 150 seconds, a hook in the first sentence, one
idea per sentence, simple Hinglish in Roman letters, real numbers and names checked against sources, a spoken
**mid-video follow line** at about 45 to 60 percent ("... toh techwithsaurav ko follow kar lijiye") and the **closing line** exactly:
"Follow kijiye techwithsaurav ko, aisi aur tech related videos ke liye." Write it in Hinglish only (Roman letters).
Facts about the world (outage causes, prices, rules, dates) must be looked up and checked before they go in a script.

## 3. Prepare the project

```
python "SKILL/scripts/prepare.py" "VOICE.mp3" --script "script_hinglish.txt" --lang hi --title "Topic" --tag "TOPIC TAG" --theme blue --presenter "CLIP.mp4"
```
No Whisper (cannot install it, or no model download)? Add `--rough`: the script's words are timed from the pauses in the voice-over (`scripts/rough_align.py`). Sentence starts are exact, single words can be ~0.3 s off, so check caption timing on the stills; prepare.py switches to this by itself when faster-whisper is missing and `--script` is given.
Add `--presenter CLIP.mp4` only when the user gives a green-screen clip; it is keyed to a cut-out with `scripts/presenter.py` (about a minute for 20 seconds of video). Creates `<voice name>_tws/` (WORK) with `transcript.txt` (spoken words with times), `captions.json` (the script's own Hinglish
words timed to the voice), `project.json` and a starter `story.js`. Without `--script` the captions are Whisper's words.
`--lang hi` for Hindi or Hinglish voices, `en` for English. The first run downloads the Whisper model once (about 1.6 GB for
Hindi; on a CPU it takes about as long as the voice-over). Tell the user before a long run.

Open `WORK/transcript.txt`. If captions.json came from a script, skim it against the transcript: words must land on the
sentence they belong to (fix single words by hand in captions.json if not).

## 4. Design the beats: every visual is made for its sentence (Scene Forge)

Read `SKILL/references/scene-forge.md` (motifs, layouts, design method), `SKILL/references/style-bible.md` (the look) and, only for fallbacks, `SKILL/references/scene-library.md`.
Cut the voice-over into beats of roughly 2 to 7 seconds, one idea each, back to back (start ~0.1 s before the first word; times from `transcript.txt`).
Then, **before touching story.js, write a one-line visual brief per beat**: `sentence -> what literally happens -> what the viewer must SEE -> motifs`.
Think like a motion designer storyboarding that exact sentence: the message the scammer sends (`chat` in a `device`), the ad (`ad`), the payment that lands (`receipt`),
the bait that grows into a trap (`stairs`), money leaving (`money`), data that must never be shared (`secrets`), the safe action (`block`), thought-vs-reality (`flip`).
Do NOT ask "which ready-made scene is closest". A scene template that merely resembles the topic is how wrong visuals (and leftover demo text) sneak in.

Pick the **look** in story.js: `look: 'saas'` (bright SaaS motion-graphic look) or leave it out for the dark HUD look. Ask the user if they have not said which they want. Both come with the same motifs, sound, follow card and outro.

Rules for the beats:
- **Bespoke first.** At least 70 percent of the beats are `F({...})` Scene Forge compositions (2 or more layers where it helps: a device + a stamp, a chat + a notification, a headline + a shield).
  A library scene (`S('stat', ...)` etc.) is allowed only when it shows exactly what the sentence says; it can also be embedded as one layer: `{m:'lib', scene:'shield', args:{...}}`.
- **Content comes from the script.** Names, amounts, messages, labels are the script's own words or clearly illustrative (a sample name, a sample UPI ID). Never leave default or demo text. Do not invent facts about the world or the channel.
- **Show the mechanism, not decoration**; colour carries meaning (green safe, red bad/scam, amber money/warning). Never the same composition twice; never the same scene type twice in a row.
- **Nothing new on screen without a sound** (the forge adds the cues itself) and nothing touching the caption zone (the stage ends at y 1200).
- No motif for what the sentence says? Write a custom `draw` function from the primitives in `engine/lib.js`, or **add a new motif** to `engine/forge-motifs2.js` (pattern and sound registration are in scene-forge.md). That is how this skill grows: never bend a wrong template.
- Typical rhythm of a 2-minute video: hook (a bespoke headline or the thing itself) -> `concept` card with the topic name -> 8 to 14 explaining beats -> a takeaway beat -> outro.

If the user wants a check-in, show the brief list as a short table and wait for OK.

## 5. Write story.js and check it

Edit `WORK/story.js` (template: `SKILL/templates/story-template.js`). Full working examples: `SKILL/example/forge-scam/story.js` (a 2-minute bespoke video, 23 beats) and `SKILL/example/forge/story.js` (every motif once); library scenes: `SKILL/example/showcase/story.js`. Begin with `var S = TWS.S, F = TWS.F;`. Use the scenes from `scene-library.md`; for anything custom use the primitives
in `engine/lib.js` and the effects in `engine/fx.js` (all listed in the library file). Find icon names with
`python "SKILL/scripts/icons.py" search <words>`. Sound needs no work: every beat and every scene already plays its synced sounds;
add `sfx` or set `bed` ('tech' default, 'calm', 'bright', 'tense', 'none') only when the story asks for it. Rules that matter:
- Frames are pure functions of time: never `Math.random()` or `Date`; use `TWS.rng(seed)`.
- Beats must not overlap, and the last one ends where the outro starts (printed by `--check`).
- The mid-video follow card and the outro start by themselves where the voice says "follow". If the report warns that no
  mid line was found, say it in the script, or set `follow: [a, b]`.

```
python "SKILL/scripts/render.py" WORK --check
python "SKILL/scripts/audit.py" WORK --strict
python "SKILL/scripts/render.py" WORK --stills 4.5,12,20.3   # one still late in each beat (when its animation has played)
```
`audit.py` is the quality monitor: it draws every beat at three moments and reports BLOCKERS (leftover demo text, content in the caption zone, text that does not fit, library scene twice in a row, no follow card) and REVIEW items (library scenes, thin stage, repeated compositions, beats without sound). Fix all blockers and read every review line before rendering.
Look at the stills (they are images; view them at full size, not only the contact sheet): clipped or overlapping text, wrong words, scenes that
do not match the sentence, empty stage areas, icon names that drew nothing, a stamp covering the text it should judge. Fix and repeat until every beat looks designed. Single stills: `--stills 12.5,40`.
To see what every scene looks like first: `python "SKILL/scripts/showcase.py" demo_scenes` then `--stills auto` on it.

## 6. Render

```
python "SKILL/scripts/render.py" WORK
```
Writes `WORK/final.mp4` (1080x1920, 30 fps, polished voice + scene-synced effects + music bed, mastered to about -14 LUFS). A 2-minute video takes
roughly 3 to 6 minutes on a laptop. `--height 1280` makes a faster 720x1280 draft. Options: `--sfx-gain 0.7` (quieter effects),
`--bed calm|tech|bright|tense|none`, `--bed-db -32` (quieter bed), `--no-bed`, `--music song.mp3 --music-gain 0.1`, `--no-polish` (voice untouched), `--no-presenter` (leave the presenter out),
`--denoise` (noisy mic), `--sfx-pack DIR`. Send the user `final.mp4` (and the script files if you wrote them).
Tell the user honestly that sound was balanced by measurement, not by ear: ask them to listen once and say if the effects or the bed are too loud.

## Fixing things later
- Wrong caption word: edit it in `WORK/captions.json`, render again.
- Beat timing or scene change: edit `story.js`, run `--stills`, render again. Nothing else needs redoing.
- Different voice take: run prepare.py again with the new file and the same `--work`; story.js is kept.
- Sound check: `python SKILL/scripts/sfx.py --audition some_folder` writes one wav per sound, a `_reel_all.wav` and a loudness catalog. Replace or add recordings: `references/sound-design.md`.
- Icon packs or sound recordings changed: `scripts/build_iconpacks.py --src ...`, `scripts/build_sfx_pack.py`.
- Custom browser (restricted machines): set `TWS_CHROMIUM` to a Chromium/Chrome executable.

## Limits
- Vertical 9:16 only. Faceless by default. A presenter is optional and only from footage the user supplies (`--presenter`). One voice-over file per video.
- The Hinglish caption alignment is by speech timing, not true forced alignment: always look at the stills.
- Forge scenes invent illustrative names and numbers (a sample student, a sample UPI ID, a member count). They are decoration, never claims: do not let them read as real facts about a real person, bank, company or the channel.
