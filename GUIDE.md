# How it works (for you, not for the AI)

You make a Meanwhile-Mayank-style reel from your phone. The AI does all the building and rendering inside the
chat; you give the topic, your voice and (if asked) a few images, and you approve each step.

## What you need
- A phone with the Gemini app (or Claude.ai / ChatGPT with code running). Nothing to install.
- This skill as a zip (GitHub → Code → Download ZIP).
- Your own voice. Record in a quiet room, phone ~15 cm from your mouth, one line at a time with small pauses.
  **WAV is safest**; m4a / mp3 work if the AI's first check says so.

## The steps

| # | You | The AI |
|---|---|---|
| 1 | Upload the zip, say "start: Meanwhile Mayank style reel" | Checks the sandbox (no installs), says READY |
| 2 | Answer the questions in one message (topic, script or voice, length, images yes/no, music) | Restates the plan, makes the reel folder |
| 3 | Approve the script, record it, upload the recording | Writes / checks the script (pain first, a clear "fix" line) |
| 4 | — | Listens to your voice, finds the exact pauses, writes the beat sheet (every 2 s something moves) |
| 5 | Approve the beat sheet | — |
| 6 | Make the missing images in a free image tool, save with the exact names, upload them | Reuses the library first, writes one prompt per missing image, cuts the props out |
| 7 | Look at the stills sheet (one picture with every beat) and say what to change ("at 0:12, …") | Builds the reel, checks titles / pacing / overlaps, sends the sheet (and a small preview video if you want) |
| 8 | Say "render" | Renders the final 1080x1920 MP4 (voice, SFX, music, −14 LUFS), checks motion, sends it |
| 9 | Download and post | Saves where it stands in `PROGRESS.md` |

If the chat stops long commands, the AI renders in pieces: it will say "run again" steps. That's normal.
To continue another day: upload the reel folder zip and say "continue my MM reel".

## Good to know
- Music: by default a quiet bed made in code (dark under the problem, calm from the fix). You can upload your own
  two tracks (one dark, one calm) instead, or have none.
- Numbers on screen get a source card only with a real source. Tell the AI where your numbers come from.
- The style is inspired by Meanwhile Mayank; nothing from his videos is used, and the reel is yours.
