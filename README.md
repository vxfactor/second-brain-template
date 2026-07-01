# Second Brain Template

A plug-and-play template that turns any empty folder into an AI second brain. Your Claude assistant reads it, writes to it, and keeps it tidy over time, so it remembers your context instead of starting cold every session. Obsidian sits on top as the free visual layer, so you can browse, link, and read everything as normal markdown notes. You do not need to be technical. You fill in a short interview once, and the setup skill builds the rest.

## The 3 things this gets right

- **Initial context.** A short guided interview captures who you are and what matters before anything else, so your assistant starts useful, not blank.
- **Folder structure.** A simple, opinionated set of folders that scales from day one to year three without a rebuild.
- **The CLAUDE.md map.** A lean routing file at the root (plus one per folder) that tells your assistant where things live and how to behave. Why: an assistant that knows the map reads less and answers better.

## Pick your flavor

Same vault, same folders, same CLAUDE.md files. Only the install method and the interview delivery differ.

| | Cowork (Claude desktop / web app) | Claude Code (terminal) |
|---|---|---|
| **What it is** | The Claude app you already use in a browser or on the desktop | The command-line version of Claude, run in a terminal |
| **Install** | Zip a plugin, upload it via Customize, attach an empty folder | Copy the template files into a folder, drop in the skill |
| **Interview** | Visual form (fill-in boxes on screen) | Text prompts (answer, or paste a brain-dump per topic) |
| **Scheduling updates** | Cowork scheduled tasks (run only while the app is open) | Cloud routines or a cron job (can run while the computer is closed) |
| **Pick this if** | You want the simplest, no-terminal path | You are comfortable in a terminal and want scheduled runs that fire on their own |

## Quickstart

### Cowork

1. Open `cowork/` and follow **cowork/README.md** to zip the plugin and upload it.
2. Create an empty folder named for your second brain and attach it to the chat.
3. Run the setup skill and answer the visual form. The skill scaffolds the folders and fills your context.

### Claude Code

1. Open `claude-code/` and follow **claude-code/README.md**.
2. Copy the `vault-template/` contents into a new project folder and drop the skill into `.claude/skills/`.
3. Open that folder in the terminal and run `/second-brain-setup`, then answer the text prompts.

Full step-by-step detail lives in each flavor's README.

## Repo layout

```
second-brain-template/
  vault-template/    The actual second brain: folders, CLAUDE.md files, Context scaffolds. Identical for both flavors.
  cowork/            Cowork flavor: the plugin folder to zip + upload, and its README.
  claude-code/       Claude Code flavor: the skill + install steps, and its README.
  prompts/           The onboarding interview and any shared prompt text.
  docs/              The reasoning behind the design. Read this for the "why".
  README.md          This file.
```

## The mindset

Start simple. Fill in the interview, let the folders sit mostly empty, and add real notes as you go. The second brain grows naturally from actual use, one saved thing at a time. Do not try to make it perfect on day one. A small, honest second brain that you actually feed beats a big, tidy one you never touch.

## Learn more

- **docs/design-decisions.md** for the why behind the structure and the choices made.
- **prompts/onboarding-interview.md** for the interview questions used during setup.
- **Obsidian** is the free app that gives you the visual layer. Download it at obsidian.md.

## Credits

Maintained by Silver AI Consulting. The structure is inspired by widely-shared second-brain setups, adapted into a plug-and-play template for Claude.
