---
name: brain-map
description: Draw this folder as a 3D map of files and the links between them, in one page that opens with a double-click. Nothing to install. Use when asked to "show me my brain", "map my brain", "visualize my notes", or after adding a lot of new pages.
---

# Brain map

You make one file, `brain.html`, that the person double-clicks to open in any browser. You
don't run anything and they don't install anything. The page works out the links, colors and
sizes by itself.

## Steps

1. **Start from the template.** Copy `scripts/brain-map.html` to `brain.html` in the folder
   root. Change nothing in it except the two places below.
2. **Set the style.** Read `DESIGN.md`. In the `brain-style` block near the top, fill in:
   - `name`: what to call the map, like "Maple Lane brain".
   - `accent`: their main brand color. `colors`: up to six brand colors, for the dots.
   - `font` and `mono`: their fonts, by name. A font that isn't on Google Fonts falls back
     to the system font, which is fine.
   - Keep the map dark, because the dots glow. Use their darkest brand color for
     `background` only if it's close to black, and keep `text` light.
   If `DESIGN.md` is still blank, leave the block as it is: it has a clean default.
3. **Paste in the files.** For every `.md` file in the folder (skip `.git`, and the root
   README, CLAUDE.md and LICENSE), add one block between `FILES START` and `FILES END`:

   ```html
   <script type="text/markdown" data-path="context/me.md">
   (the file's text, exactly as it is)
   </script>
   ```

   `data-path` is the file's path from the folder root. Don't summarize or tidy the text: the
   links come from it. If a file contains `</script`, write it as `<\/script`.
4. **Save and hand it over.** If you can write files, save `brain.html` in the folder root and
   tell them to double-click it. If you can't (most phone and chat apps), give them the whole
   file to save as `brain.html` and open on a computer.
5. **Tell them what's there,** in one line: how many files you pasted in, and anything that
   stands out, like a file nothing links to.

## What they'll see

- Each file is a glowing dot, colored by what kind of file it is (who you are, rules, what's
  true now, decisions, design, people, projects, skills).
- The core files sit big in the middle and stay there: `AGENTS.md`, `STATE.md`,
  `DECISIONS.md`, `DESIGN.md` and everything in `context/`. Skills and notes orbit around
  them, grouped by folder (people, projects, ideas and so on), so the core never gets lost as
  notes pile up.
- The **Notes** button (or the N key) hides every note and leaves the core system and skills.
  Press it again to bring the notes back.
- Lines are the links between files: markdown links, `[[wiki links]]`, and file paths in
  backticks. Hover a dot to light up its links. Click it to read the file in a side panel.
- The legend at the bottom left hides or shows each kind of file. "Find a file" jumps to one.

## Where it stops

- `brain.html` holds a copy of every file's text. It's in `.gitignore` so it never gets
  committed. Don't post it or send it to anyone but the person whose brain it is.
- The page loads its 3D drawing library and fonts from the web, so opening it needs an
  internet connection. Without one it says so.
- It's made for a computer screen. A phone may not open a saved page with its scripts
  running, so on a phone, open it on a computer instead.

## How you know it worked

- `brain.html` opens and the title line shows a file count that matches how many files you
  pasted in, and how many of them are core files.
- If it shows "No files in this map yet", the file blocks are missing or outside
  `FILES START` and `FILES END`.
