# Skills from other people

These skills were made by someone else and copied in under their licenses. Each folder keeps
its `LICENSE`.

| Skill | Source | License | Copied at | What we changed |
|---|---|---|---|---|
| `ig-reel` | [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | MIT | `d03c56b` | Its notes (voice, swipe file, log) live in `notes/instagram/` instead of `~/.claude/instagram/`, so they stay in this folder |
| `ig-caption` | same | MIT | `d03c56b` | Nothing |
| `ig-human` | same | MIT | `d03c56b` | Nothing |
| `notes/instagram/voice.md` | same, `templates/voice.md` | MIT | `d03c56b` | Opening lines say where it lives |

## Installed, not copied

`make-reel` is ours. It installs HeyGen's HyperFrames skills
([heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), Apache 2.0) the way that
project's README says, with `npx skills add heygen-com/hyperframes`. HeyGen asks for that because
its skills must match the HyperFrames version that renders the video, so a copy here would go
stale.
