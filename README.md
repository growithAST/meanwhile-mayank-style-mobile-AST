# MM Style Reels: mobile & cloud edition

Make finished **9:16 tactile science / myth-buster reels** (the "chai video" style) **from your phone**: upload this
skill to Gemini (or Claude.ai, or any chat that runs Python), give a topic or your voice-over, and download the
final **1080x1920 30 fps MP4** with your voice, sound effects and music, rendered right inside the chat.

This is the cloud port of [`growithAST/mm-reels`](https://github.com/growithAST/mm-reels). The look, pacing and
rules are the same (the approved V4 "Chai & Iron" demo is ported 1:1 and matched frame by frame); the machinery is
new: **pure Python, zero installs, no internet**.

| Old (mm-reels) | Here |
|---|---|
| HyperFrames + GSAP + Node 22 + Chrome | `scripts/mm_engine.py` (Pillow + NumPy), GSAP-style timeline in a `reel.py` |
| rembg (model download) | `scripts/cutout.py` (colour-distance matte, flood fill, halo suppression; OpenCV optional) |
| whisper.cpp | the AI listens to the upload + `scripts/align_voice.py` (pause detection, phrase fitting) |
| ffmpeg filter graphs for SFX, music bed, loudnorm | `scripts/mm_audio.py` (8 SFX made in code, ducking, −14 LUFS, limiter) |
| `npx hyperframes render` | `python3 reel.py` → ffmpeg / imageio-ffmpeg / PyAV / OpenCV / pure-Python AVI, whatever exists |

## Use it on your phone (Gemini app)

1. Download this repo as a zip (GitHub → Code → Download ZIP).
2. In the Gemini app, start a chat and upload the zip (or add it to a Gem's knowledge), then say:
   **"Use the skill in this zip (SKILL.md). Start: make me a Meanwhile Mayank style reel."**
3. Answer the questions in one message, approve the script and beat sheet, record your voice-over on the phone
   and upload it, upload any images it asks for (made in the free Gemini / ChatGPT image tool).
4. It sends you a still sheet to check, then the final MP4 to download and post.

Claude.ai (with code execution), ChatGPT, Colab, a laptop: the same. On a computer you can also just run
`python3 scripts/check_cloud_env.py` and `python3 templates/starter/reel.py`.

## Try it

```bash
python3 scripts/check_cloud_env.py              # what this sandbox has, render speed
python3 templates/starter/reel.py --snap        # stills of the 10 s starter -> templates/starter/out/snaps/_sheet.jpg
python3 templates/starter/reel.py               # 10 s MP4 + motion QC
python3 examples/chai_v4/reel.py                # the 39.5 s V4 chai demo
```

Measured on the port's test machine (8-core Mac, 4 jobs): starter 10 s in 14 s, chai 39.5 s in 59 s (about 4.6 min
on one core). Motion gate (`scripts/qc_motion.py`): starter PASS (median 10.6), chai PASS (median 8.3; the
HyperFrames original scored 7.7).

## What's inside

`SKILL.md` (the agent instructions) · `GUIDE.md` (plain guide for people) · `scripts/` · `templates/` (starter
`reel.py` + planning templates) · `examples/chai_v4/` · `references/` (style rules) · `assets/` (Anton + Noto Serif,
grain, 8 code-made SFX, image library of 9 plates + 21 cut-out props). About 25 MB.

---
**Note:** this skill recreates a *style* of reel inspired by Meanwhile Mayank's science reels. It is not affiliated
with or endorsed by Meanwhile Mayank, and it contains no content from his videos: all images are our own, all
sounds are made in code, and you bring your own topic, voice and music. By Grow With AST.
