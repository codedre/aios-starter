---
name: make-reel
description: Turn raw phone clips into a short captioned video in your brand colors, with B-roll, then make five versions with different hooks to post as trial reels. Use when someone drops clips in and says "make this a reel", "make an ad from these" or "give me hook versions".
---

# Make a reel from raw clips

The person films a few raw clips. You turn them into one short video that looks like their
brand, then five versions that differ only in the first few seconds, so they can test hooks.
The video editing comes from HyperFrames (HeyGen, open source, Apache 2.0). The hooks come
from `ig-reel`.

## Once per computer

1. Check for Node.js 22.19 or newer and FFmpeg. HyperFrames needs both. If one is missing,
   say which in plain words and ask before installing anything.
2. Get the HyperFrames skills the way HeyGen's README says. Ask first, then run
   `npx skills add heygen-com/hyperframes` and pick **Core Skills**. Source and credit:
   https://github.com/heygen-com/hyperframes

## Each video

1. Make a folder `videos/YYYY-MM-DD-<name>/` and ask the person to drag their clips into
   `videos/YYYY-MM-DD-<name>/clips/`. Video files stay out of Git (see `.gitignore`).
2. Read `DESIGN.md` for colors, fonts and words, and `context/me.md` for who this is for.
3. Follow the `hyperframes` skill: transcribe, add captions in the `DESIGN.md` colors, add
   B-roll from their own clips first. Music isn't included: use a track they give you, or
   ask before using HeyGen's music library (it needs a free sign-in). Render a draft and
   look at the frames yourself before you show it.
4. Show the draft. Change one thing at a time until they say it's right.

## Five hook versions (a good Monday job)

1. Run `ig-reel` on the finished video's idea for five hooks from five different formulas,
   and score them.
2. Make five renders that change only the first three seconds: the hook line, its on-screen
   text and the opening clip. Name them `v1` to `v5`.
3. Hand them over with the hook for each. They post them as trial reels and see which one
   wins. Note the winner in `DECISIONS.md`.

## Where it stops for approval

- Installing anything, signing in to anything, or anything that costs money or credits
  (some HyperFrames music, voice and AI-video options do). Say what it costs first.
- Posting or uploading. This skill makes files. The person posts.

## How you know it worked

The MP4s play, the captions are readable and in the `DESIGN.md` colors, and you looked at the
first three seconds of every version yourself.
