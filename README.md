# Your AI operating system: starter folder

Made by Andre Shonubi ([codedre](https://codedre.com)). Free to copy and make your own.
Download it as a ZIP (steps below) and put the folder on your desktop. On GitHub? You can click
**Use this template** at the top of this page instead to get your own private copy.

This folder is a brain for your agents. It's plain text files that every agent reads before
it starts working. Agents forget between conversations. This folder doesn't. And because it's
just files, you can switch agent apps later (one app today, another tomorrow) without starting
over.

## What's in here

| File | What it holds | How often it changes |
|---|---|---|
| `AGENTS.md` | The front door. What to read first, where everything is, which agent owns what | When you add an agent or a folder |
| `context/me.md` | Who you are, what you run, how you talk | Rarely |
| `context/rules.md` | The rules that never change, like "nothing goes out without my yes" | Rarely |
| `STATE.md` | What's true right now: what's live, what's stuck, what's next | Every week or so |
| `DECISIONS.md` | Calls you've made and why, so agents stop asking again | When you decide something |
| `DESIGN.md` | How everything you make should look: colors, fonts, words | When your brand changes |
| `inbox.md` | Ideas and to-dos you dump to look at later | All the time |
| `notes/` | One page per person, company or project | As you learn things |
| `skills/` | One folder per job you've explained more than once | When a job repeats |
| `scripts/` | Templates for small tools, like the brain map | Rarely |

## Your first 10 minutes

1. **Download it and put it on your desktop.** On this page, tap **Code**, then **Download
   ZIP**. Open the ZIP and move the folder to your desktop.
2. **Point your AI at the folder.** In the AI app you already use, make a project and point it
   at this folder: a Claude Cowork project, or a project in Codex (in the ChatGPT app). See
   "Where to keep it" below for phones and other apps.
3. **Jump-start it with what your AI already knows.** If you already use ChatGPT or Claude, it
   knows a lot about you. Paste this:

   > Read AGENTS.md. Using everything you already know about me from our past chats and memory,
   > fill in this folder: who I am, what I run, how I talk, my rules, what I'm working on, and
   > the calls I've made. Mark anything you guessed. Then run the interview-me skill and ask me
   > only about what's still blank.

   New to AI, or want a clean start? Paste this instead: "Read AGENTS.md and run the
   interview-me skill. Ask me one question at a time."
4. **Add your style.** If you have a design system, a website or a brand guide, paste this:

   > Read AGENTS.md and run the design-guide skill. Here's my [website link / brand guide].
   > Turn it into my design guide in DESIGN.md.

   No brand yet? Just say "run the design-guide skill" and it interviews you.
5. **Test it.** In a new chat, ask: "Read AGENTS.md and tell me who I am and what's stuck." If
   the answer is right, it works.

If your agent can't write files (most phone and chat apps), it gives you each finished file
instead: save each one into your project in place of the blank one.

Later, fill in the team section in `AGENTS.md` once you have more than one agent, and add a rule
to `context/rules.md` every time an agent does something you didn't want.

## Where to keep it

Pick one. You can move later.

- **On your phone (Claude or ChatGPT app):** download the ZIP (on this page: **Code**, then
  **Download ZIP**), tap it in your Files app to unzip it, then make a Project in the app and
  add five files: `AGENTS.md`, `STATE.md`, `DECISIONS.md`, `context/me.md` and
  `context/rules.md`, plus `DESIGN.md` when you get to your style. Free ChatGPT holds five
  files per project, so there, put your finished design guide in the project's instructions. Your agent can read them but can't
  save changes back, so when it updates a file, save the new version into the Project yourself.
- **ChatGPT or Claude on a computer:** keep the folder on your desktop, then make a project in
  Codex (in the ChatGPT app) or Claude Cowork that points at the folder. The agent writes
  straight into the files, and can draw on your past chats where the app's memory is on.
- **Claude Code:** open Claude Code in this folder. It reads `CLAUDE.md`, which points to `AGENTS.md`.
- **Codex and most other coding agents:** open them in this folder. They read `AGENTS.md` on their own.
- **On GitHub:** click **Use this template** for a private copy, then clone it wherever your
  agent runs.
- **Several apps at once:** a private GitHub repo. Every app clones it, and each one pulls
  before it reads and pushes after it writes.

## See your brain (on a computer)

Ask your agent to "show me my brain". It runs the brain-map skill and makes one file,
`brain.html`, styled with your `DESIGN.md`. Double-click it to open it in your browser:
nothing to install.

It draws every file as a glowing dot and every link between files as a line, in 3D. Your core
files sit big in the middle, with notes orbiting in groups by folder. Click a dot to read the
file, or press **Notes** to hide the notes and see just the core. It needs an internet connection to draw, and the page stays on your
computer.

## Keep it small

- One fact lives in one place. If two files disagree, fix one of them.
- `STATE.md` holds only what's true now: update the lines that changed and the date. Keep it
  under a page.
- `DECISIONS.md` is added to, never edited. Newest on top.
- No passwords, API keys or card numbers in here, ever. Use a password manager.
- When an agent couldn't find something it needed, add a line to the table in `AGENTS.md`
  so the next one can.

## Want help?

If you want this set up for your business, book a call: codedre.com/call.
