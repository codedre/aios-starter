# AGENTS.md

This folder is [YOUR NAME]'s operating system: who they are, what they run, what they
decided, and how their recurring jobs get done. Any agent can pick it up and work.

This file is a map. It says where things are, not what they say. Read the file it points to.

## Read first, every time

1. This file
2. `STATE.md`: what's true right now. If it disagrees with something else, it wins.
3. `context/me.md`: who I am and how I talk
4. `context/rules.md`: the rules that never change

Stop there unless the task needs more.

If `context/me.md` is still blank, offer to run `skills/interview-me/` before anything else.

## Where things are

| You need | Go to |
|---|---|
| What's true now, what's stuck, what's next | `STATE.md` |
| Why something is the way it is | `DECISIONS.md` (newest first; don't reopen a settled call) |
| A person, company or project | `notes/`, one page each |
| Something I dumped to look at later | `inbox.md` |
| Filling in this folder, or "interview me" | `skills/interview-me/SKILL.md` |
| How anything I make should look | `DESIGN.md` (fill it in with `skills/design-guide/`) |
| How to do a recurring job | `skills/<name>/SKILL.md` |

If you had to search for something that should have been in this table, add the row.

## The team

Route work by who owns it. The orchestrator hands work out, checks it and reports back to me.

| Agent | Owns |
|---|---|
| [Orchestrator name] | Takes every request, hands it to the right agent, checks the result, reports to me |
| [Inbox agent name] | My email and calendar: sorts, summarizes, drafts. Never sends |
| [Research agent name] | Finds things out and writes them up in `notes/` |

## When you finish a task

Before you tell me it's done, write down what changed:

| What changed | Where it goes |
|---|---|
| Something true right now | `STATE.md` (rewrite the line) |
| A call I made, and why | `DECISIONS.md` (add it at the top) |
| A fact about a person, company or project | its page in `notes/` |

Then say what you wrote to, or say "nothing lasting changed" and why.

## Task states

Working, Blocked (ends in a question I can answer in one word), or Done (it's true and you
can show me). Nothing else.
