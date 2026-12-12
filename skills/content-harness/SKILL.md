---
name: content-harness
description: Run a week of content end to end. Pick topics, film one raw take per topic, turn each take into captioned versions in your brand, polish graphics with an image model if you have one, and approve what goes out. Use when someone says "run my content week", "what should I film", or drops raw footage in and wants posts back.
---

# Content harness: from topics to posts you approve

This skill chains the others. It doesn't edit video itself: `make-reel` does that.
Nothing gets posted. The person approves every piece and posts it themselves.

## Before the first run

- `DESIGN.md` is filled in (run `design-guide` if not). Every caption, color and graphic
  comes from it.
- `context/me.md` says who the content is for and what the person sells.
- For the video steps: the `make-reel` setup is done on this computer (Node and FFmpeg).
  On a phone, stop after step 2 and film; finish the rest at a computer.

## 1. Topics (5 minutes)

1. Read `context/me.md`, `DESIGN.md` and any notes in `notes/`. Ask what happened this week:
   a question a client asked, a win, a mistake, something they're tired of explaining.
2. Give five topic ideas. Each is one line: the topic, who it's for, and the one thing the
   viewer should do or believe after watching.
3. The person picks one to three. Save them to `notes/content/YYYY-MM-DD-topics.md`.

## 2. What to film (2 minutes)

For each picked topic, write a short shot list they can film on their phone in one go:
the opening line to say to camera, three points, a closing line, and two B-roll shots
(hands, the space, the product). Keep it under 60 seconds of talking. Vertical, good light,
phone close to their face.

## 3. Raw footage in, versions out

1. Ask them to drag the takes into `videos/YYYY-MM-DD-<topic>/clips/`.
2. Run `make-reel` on each take: captions in the `DESIGN.md` colors, B-roll from their own
   clips, then five versions with different hooks.
3. For each version, run `ig-caption` for the caption and `ig-human` to check it sounds
   like them.

## 4. Polish graphics (optional)

Only if they have an image or video model connected (for example Higgsfield, Adobe Firefly
or Leonardo) and say yes for this run:

- Make a cover image or a short animated opener from a still of their own clip, in the
  `DESIGN.md` colors.
- Say what each generation costs in credits before you run it. Never buy credits, start a
  trial or change a plan. Free allowances are often limited to the tool's website, so if
  the connection can't use them, say so and stop.

## 5. Approve

Write `notes/content/YYYY-MM-DD-board.md`: one row per piece with the file, the hook, the
caption and an Approve / Change / Drop column. Go through it with the person. Only approved
pieces move to `videos/YYYY-MM-DD-<topic>/approved/`. They post them; you don't.

## After posting

A week later, ask which version did best (views, saves, follows). Note the winning hook
and why in `DECISIONS.md`, and use it to shape next week's topics.
