# Your AI operating system: starter folder

Made by Andre Shonubi ([codedre](https://codedre.com)). Free to copy and make your own.

**What this is:** a folder of plain text notes about you and your business. Your AI reads it
before it helps you, so you stop explaining yourself every time. AI apps forget between chats.
This folder doesn't. And because it's just files, you can switch AI apps later and keep
everything.

## Set it up in 10 minutes

You need a computer and the AI app you already use (ChatGPT or Claude). On a phone? See
[Using a phone](#using-a-phone) below.

1. **Download the folder.** At the top of this page, click the green **Code** button, then
   **Download ZIP**. Open the ZIP file and drag the folder inside it to your desktop.

2. **Connect your AI to the folder.** In your AI app, make a new project and pick this folder:
   a Cowork project in the Claude app, or a Codex project in the ChatGPT app. Your AI can now
   read the files and fill them in.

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

5. **Test it.** Start a new chat in the same project and ask: "Who am I, and what's stuck?" If
   the answer sounds like you, it works.

If your AI can't save files (most phone and chat apps can't), it shows you each finished file
instead. Save each one into your project in place of the blank one with the same name.

## What's in the folder

You don't need to open these yourself. Your AI reads and updates them.

| File | What it's for |
|---|---|
| `AGENTS.md` | The front page. Tells your AI what to read first and where everything is |
| `context/me.md` | Who you are, what you do, how you talk |
| `context/rules.md` | Your rules, like "nothing leaves without my yes" |
| `STATE.md` | What's happening right now: what's live, what's stuck, what's next |
| `DECISIONS.md` | Choices you've made and why, so your AI stops asking again |
| `DESIGN.md` | Your look: colors, fonts and the words you use |
| `inbox.md` | Ideas and to-dos to look at later |
| `notes/` | One page per person, company or project |
| `skills/` | Saved steps for jobs you do more than once |
| `scripts/` | The page that draws your brain map (see below) |

`CLAUDE.md` just points Claude to `AGENTS.md`, so every AI app reads the same thing.

## After today

- **When your AI does something you didn't want,** tell it "add a rule" and say what. It goes
  in `context/rules.md`, so it doesn't happen again.
- **When you make a decision,** tell your AI. It writes it in `DECISIONS.md`.
- **When you add a second AI helper** (one for email, one for social posts, and so on), fill in
  the team section in `AGENTS.md`. Give each helper one job.

## Using a phone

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

- **Claude Code:** open Claude Code in this folder. It reads `CLAUDE.md`, which points to
  `AGENTS.md`.
- **Codex and most other coding tools:** open them in this folder. They read `AGENTS.md` on
  their own.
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
