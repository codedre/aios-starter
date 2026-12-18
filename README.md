# Your AI operating system: starter folder

Made by Andre Shonubi ([codedre](https://codedre.com)). Free to copy and make your own.

**What this is:** a folder of plain text notes about you and your business. Your AI reads it
before it helps you, so you stop explaining yourself every time. AI apps forget between chats.
This folder doesn't. And because it's just files, you can switch AI apps later and keep
everything.

## Before you start

Get one AI desktop app on your computer and sign in. A laptop works best. Pick the one that
matches the AI you already pay for:

- **Claude:** download the Claude desktop app from [claude.com/download](https://claude.com/download)
  and sign in. You'll use its **Code** tab (that's Claude Code, and you don't need to type any
  commands). It needs a paid Claude plan (Pro or higher).
- **ChatGPT:** download the ChatGPT desktop app from
  [chatgpt.com/download](https://chatgpt.com/download) and sign in. You'll use **Codex** inside
  it. Codex comes with ChatGPT plans, but check that yours includes it.

**Talk to it.** Talking is faster than typing. Use your app's dictation (the microphone in
the chat box), or get [Handy](https://handy.computer/) if you want it in every app. It's free,
works in any text box, works offline, and runs on Mac, Windows
and Linux.

Only have a phone? See [Using a phone](#using-a-phone) below.

## Set it up in 10 minutes

1. **Download the folder.** At the top of this page, click the green **Code** button, then
   **Download ZIP**. Open the ZIP file and drag the folder inside it to your desktop.

2. **Open the folder in your desktop app.** In the Claude app, click the **Code** tab, then
   **Open folder** and pick this folder. In the ChatGPT app, pick **Codex** and open this
   folder. Your AI can now read the files and fill them in.

3. **Let your AI fill it in.** If you've used ChatGPT or Claude before, it already knows a lot
   about you. Paste this:

   > Fill in this folder with everything you already know about me from our past chats. Mark
   > what you guessed. Then run interview-me and ask me about what's still blank.

   New to AI, or want to start fresh? Paste this instead: "Run the interview-me skill. Ask me
   one question at a time."

   A **skill** is a saved set of steps for one job. interview-me is the one that asks you
   questions and writes your answers into the right files.

4. **Add your look.** Have a website, a brand guide, or a screenshot of a style you like? Paste
   this:

   > Run the design-guide skill. Here's my [website / brand guide / screenshot]. Turn it into
   > my design guide in DESIGN.md.

   No brand yet? Just say "Run the design-guide skill" and it asks you a few questions instead.

5. **Test it.** Start a new chat on the same folder and ask: "Who am I, and what's stuck?" If
   the answer sounds like you, it works.

Your desktop app saves your answers straight into the folder. If it asks before it changes a
file, say yes.

## What's in the folder

You don't need to open these yourself. Your AI reads and updates them.

| File | What it's for |
|---|---|
| `AGENTS.md` | The front page. Tells your AI what to read first and where everything is |
| `context/me.md` | Who you are, what you do, how you talk |
| `context/rules.md` | Your rules, like "nothing leaves without my yes" |
| `STATE.md` | What's happening right now: what's live, what's stuck, what's next |
| `DECISIONS.md` | Choices you've made and why, so your AI stops asking again |
| `DESIGN.md` | Your brand guide: colors, fonts, logo, voice and the words you use |
| `inbox.md` | Ideas and to-dos to look at later |
| `notes/` | One page per person, company or project |
| `skills/` | Saved steps for jobs you do more than once |
| `scripts/` | The page that draws your brain map (see below) |

`CLAUDE.md` just points Claude to `AGENTS.md`, so every AI app reads the same thing.

## Skills you get

Say the skill's name to your AI, like "Run make-reel".

| Skill | What it does |
|---|---|
| `interview-me` | Asks you questions and fills in this folder |
| `design-guide` | Writes your brand guide into `DESIGN.md`, from your website, your brand or a few questions |
| `content-harness` | Runs a content week: picks topics, tells you what to film, turns your raw takes into captioned versions in your brand, and gives you a board to approve before anything goes out |
| `make-reel` | Turns raw phone clips into a short video with captions in your brand colors and B-roll. Then makes five versions with different hooks to post as trial reels |
| `ig-reel` | Writes a Reel from one idea: three hooks, scored, then the script and on-screen text |
| `ig-caption` | Writes the caption and shows you what people see before "... more" |
| `ig-human` | Cleans AI-sounding words out of anything you're about to post |

**One-time setup for video:** `make-reel` needs two free tools on your laptop, Node.js and
FFmpeg, plus HeyGen's free HyperFrames skills. Your AI checks and walks you through it, and
asks before it installs anything. Music isn't included: bring your own track, or use HeyGen's
music library, which needs a free sign-in. Some voice and AI-video options cost credits; it asks
before using those too.

**Want a deeper editor?** Nate Herk's free [Herk Edit Kit](https://github.com/nateherkai/herk-edit-kit)
cuts silences and mistakes, times captions precisely and plans hooks. It's a bigger, separate
install (Git, Node.js 22, FFmpeg and Chrome), so set it up after today if you want more.

**The Instagram skills** work as soon as you open the folder. Their scoring tools need Python 3,
which your AI can check for. They read your voice from `notes/instagram/voice.md`. Nothing gets
posted for you: they write, you post.

Credits: the Instagram skills are from Jake Schincariol's
[instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT). Video
editing is [HyperFrames](https://github.com/heygen-com/hyperframes) by HeyGen (Apache 2.0).
Details in `skills/THIRD-PARTY.md`.

## After today

- **When your AI does something you didn't want,** tell it "add a rule" and say what. It goes
  in `context/rules.md`, so it doesn't happen again.
- **When you make a decision,** tell your AI. It writes it in `DECISIONS.md`.
- **When you add a second AI helper** (one for email, one for social posts, and so on), fill in
  the team section in `AGENTS.md`. Give each helper one job.

## Using a phone

No computer handy? This works too.

1. On this page, tap **Code**, then **Download ZIP**. Tap the ZIP in your Files app to unzip
   it.
2. In the Claude or ChatGPT app, make a Project and add these files: `AGENTS.md`, `STATE.md`,
   `DECISIONS.md`, `context/me.md` and `context/rules.md`. Add `DESIGN.md` when you get to your
   look.
3. Free ChatGPT holds five files per project, so there, paste your finished design guide into
   the project's instructions instead.

On a phone your AI can read the files but can't save changes. When it updates a file, save the
new version into the Project yourself.

## Other ways to keep it

Pick one. You can move later.

- **Another coding tool** (Cursor, or Claude Code or Codex in a terminal): open it in this
  folder. It reads `AGENTS.md` on its own (Claude Code reads `CLAUDE.md`, which points there).
- **GitHub** (a website that stores folders like this one online, with their history): click
  **Use this template** at the top of this page for your own private copy, then copy it to
  wherever your AI runs.
- **Several AI apps at once:** keep it as a private GitHub copy. Each app gets the latest
  version before it reads, and saves its changes back after it writes.

## See your brain (on a computer)

Ask your AI to "show me my brain". It runs the brain-map skill and makes one file,
`brain.html`, in your colors from `DESIGN.md`. Double-click it to open it in your web browser.
Nothing to install.

It draws every file as a glowing dot and every link between files as a line, in 3D. Your core
files sit big in the middle, with notes orbiting in groups by folder. Click a dot to read the
file, or press **Notes** to hide the notes and see just the core. It needs an internet
connection to draw, and the page stays on your computer.

## Keep it tidy

- Each fact lives in one place. If two files disagree, fix one of them.
- `STATE.md` holds only what's true now. Update the lines that changed and the date at the
  top. Keep it under a page.
- `DECISIONS.md` only gets added to, never edited. Newest on top.
- Never put passwords, API keys or card numbers in here. Use a password manager.
- If your AI couldn't find something it needed, have it add a line to the table in
  `AGENTS.md` so it finds it next time.

## Want help?

If you want this set up for your business, book a call: codedre.com/call.
