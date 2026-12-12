# Your AI operating system: starter folder

Made by Andre Shonubi ([codedre](https://codedre.com)). Free to copy and make your own.
Click **Use this template** at the top of this page to get your own private copy.

This folder is a brain for your agents. It's plain text files that every agent reads before
it starts working. Agents forget between conversations. This folder doesn't. And because it's
just files, you can switch agent apps later (Grok Bot today, something else tomorrow) without
starting over.

## What's in here

| File | What it holds | How often it changes |
|---|---|---|
| `AGENTS.md` | The front door. What to read first, where everything is, which agent owns what | When you add an agent or a folder |
| `context/me.md` | Who you are, what you run, how you talk | Rarely |
| `context/rules.md` | The rules that never change, like "nothing goes out without my yes" | Rarely |
| `STATE.md` | What's true right now: what's live, what's stuck, what's next | Every week or so |
| `DECISIONS.md` | Calls you've made and why, so agents stop asking again | When you decide something |
| `inbox.md` | Ideas and to-dos you dump to look at later | All the time |
| `notes/` | One page per person, company or project | As you learn things |
| `skills/` | One folder per job you've explained more than once | When a job repeats |
| `scripts/` | Small tools, like the brain map | Rarely |

## Your first 10 minutes

1. **Put the folder where your agent can read it.** See "Where to keep it" below. On a phone,
   that's a Project in the Claude or ChatGPT app.
2. **Let it interview you.** Paste one of these into a chat that can see the folder:
   - **New to AI, or starting clean:** "Read AGENTS.md and run the interview-me skill. Ask me
     one question at a time."
   - **Already use ChatGPT or Claude:** "Read AGENTS.md. Using everything you already know about
     me from our past chats and memory, fill in this folder: who I am, what I run, how I talk, my
     rules, what I'm working on, and the calls I've made. Mark anything you guessed. Then
     interview me only about what's still blank."
3. **Save what it wrote.** If your agent can write files, it already did. In a phone or chat
   app, it gives you each finished file: save each one into your Project in place of the blank.
4. **Test it.** In a new chat, ask: "Read AGENTS.md and tell me who I am and what's stuck." If
   the answer is right, it works.

Later, fill in the team table in `AGENTS.md` once you have more than one agent, and add a rule
to `context/rules.md` every time an agent does something you didn't want.

## Where to keep it

Pick one. You can move later.

- **On your phone (Claude or ChatGPT app):** download the ZIP (on this page: **Code**, then
  **Download ZIP**), tap it in your Files app to unzip it, then make a Project in the app and
  add five files: `AGENTS.md`, `STATE.md`, `DECISIONS.md`, `context/me.md` and
  `context/rules.md`. Five files fits the free ChatGPT plan. Your agent can read them but can't
  save changes back, so when it updates a file, save the new version into the Project yourself.
- **ChatGPT or Claude on a computer:** unzip the folder on your desktop, then make a project
  in Codex (in the ChatGPT app) or Claude Cowork that points at the folder. The agent writes
  straight into the files, and can draw on your past chats where the app's memory is on.
- **Grok Bot:** keep the folder on the Bots' shared computer, or in a private GitHub repo the
  Bots can read. In each Bot's instructions, add: "Before any task, read AGENTS.md in
  [where the folder is] and follow it."
- **Claude Code:** open Claude Code in this folder. It reads `CLAUDE.md`, which points to `AGENTS.md`.
- **Codex and most other coding agents:** open them in this folder. They read `AGENTS.md` on their own.
- **Several apps at once:** a private GitHub repo. Every app clones it, and each one pulls
  before it reads and pushes after it writes.

## See your brain (on a computer)

Ask any agent to "show me my brain", or run this yourself from the folder:

```bash
python3 scripts/brain-map.py --open
```

It draws every file as a glowing dot and every link between files as a line, in 3D. Click a
dot to read the file. It needs Python 3 and an internet connection, and the page it makes
(`brain.html`) stays on your computer.

## Keep it small

- One fact lives in one place. If two files disagree, fix one of them.
- `STATE.md` is rewritten, not added to. Keep it under a page.
- `DECISIONS.md` is added to, never edited. Newest on top.
- No passwords, API keys or card numbers in here, ever. Use a password manager.
- When an agent couldn't find something it needed, add a line to the table in `AGENTS.md`
  so the next one can.

## Want help?

If you want this set up for your business, book a call: codedre.com/call.
