# Instructions for the Qwen-TTS bot — JAPANESE audio job

You are on the headless Qwen-TTS workstation. This job generates **Japanese (ja-JP)**
speech clips. Same workflow as the French job, but Japanese text + Japanese voices.

This folder is self-contained.

## Goal
Generate the mp3 clips listed in `audio-manifest.json` into `qwen-out/`, named EXACTLY
as the manifest says (content-hash filenames — do not rename). ~486 clips.

## Step 1 — check Japanese support on this box
Confirm the local Qwen TTS can synthesize **Japanese**. Check `~/qwen_tts_server.py` /
the model card for a Japanese language option and Japanese-capable **voices**. Then:
- Fill `ROLE_TO_VOICE` in `generate.py` with real Japanese voices (2-3 female + 2-3 male).
- Ensure the request sends the correct language for Japanese (the harness sends
  `"language": "japanese"` — adjust to whatever value your server expects, e.g. "ja"/"jp").
- If the model does NOT support Japanese, STOP and report that back — do not generate
  garbled output.

## Step 2 — keep the approved voice settings
`generate.py` already uses the approved profile: temperature 0, repetition_penalty 1.3,
a neutral Japanese style instruction. Leave those as-is (adjust only param LOCATION if
your server needs it elsewhere, exactly as you did for the French job).

## Step 3 — run
```
python3 generate.py audio-manifest.json
```
Writes `qwen-out/<hash>.mp3`, skips already-done files (resumable). Mono, ~24 kHz.

## Step 4 — send back
```
git add qwen-out
git commit -m "Qwen JP audio (<N> clips)"
git push origin HEAD:tts-jobs
```
(or tar `qwen-out/` back if this box has no push access to japanese-media).

## Notes
- `text` in the manifest is already clean Japanese (furigana parentheses stripped) — feed
  it verbatim; the model reads the kanji.
- The Mac side stages returned clips into source-materials/japanese/audio and publishes to
  the japanese-media CDN; the app references these exact filenames.
