# Second Brain Template

A plug-and-play template that turns any empty folder into an AI second brain. Your Claude assistant reads it, writes to it, and keeps it tidy over time, so it remembers your context instead of starting cold every session. Obsidian sits on top as the free visual layer, so you can browse, link, and read everything as normal markdown notes. You do not need to be technical. You fill in a short interview once, and the setup skill builds the rest.

## The 3 things this gets right

- **Initial context.** A short guided interview captures who you are and what matters before anything else, so your assistant starts useful, not blank.
- **Folder structure.** A simple, opinionated set of folders that scales from day one to year three without a rebuild.
- **The CLAUDE.md map.** A lean routing file at the root (plus one per folder) that tells your assistant where things live and how to behave. Why: an assistant that knows the map reads less and answers better.

## One plugin, two ways to install

This repo is a single plugin called `second-brain`. It installs the same skill, builds the same vault, and works the same whether you run Claude Code or Claude Cowork. The two only differ in how you install it and how the interview is delivered.

- **Claude Code** runs in the terminal, the VS Code extension, JetBrains IDEs, a desktop app, and the web at claude.ai/code. It installs the plugin from this GitHub repo with two commands.
- **Claude Cowork** runs in the Claude Desktop app (macOS, Windows, Linux beta) on a paid plan (Pro, Max, Team, Enterprise). It is not on the web or on mobile. You switch to it with the mode selector (Chat / Cowork) in Claude Desktop, and you install the plugin through the Plugins UI.

This repo is a plugin marketplace: it has `.claude-plugin/marketplace.json` at the root, so both tools can install the plugin straight from GitHub.

## Quickstart

### Claude Code (copy-paste commands)

In Claude Code, run:

```
/plugin marketplace add vxfactor/second-brain-template
/plugin install second-brain@second-brain-template
/second-brain:second-brain-setup
```

The first command registers this repo as a marketplace, the second installs the plugin, and the third runs the setup skill, which scaffolds the folders and walks you through the interview.

### Claude Cowork (UI)

1. Open the **Cowork** tab in Claude Desktop.
2. Open **Customize** in the left sidebar, then open the **Plugins** tab.
3. Under **Personal plugins**, click the **+**, then **Add marketplace**.
4. Choose **Add from a repository** and enter `vxfactor/second-brain-template`.
5. Install the **Second Brain** plugin. (You can also upload a custom plugin file instead.)
6. Run the setup skill from the **/** or **+** skills menu.

### Manual path (no plugin, either tool)

Prefer not to install a plugin? Copy the contents of `vault-template/` into a new folder and open it. In Claude Code, open the folder. In Cowork, use **Work in a folder**. The vault works the same, you just fill it in by hand.

## Repo layout

```
second-brain-template/
  .claude-plugin/
    marketplace.json   Makes this repo installable as a plugin marketplace.
  plugin/              The second-brain plugin: .claude-plugin/plugin.json + skills/second-brain-setup/ (with its references/).
  vault-template/      The human-readable scaffold: folders, CLAUDE.md files, Context scaffolds. Also the manual-copy path.
  prompts/             The onboarding interview and any shared prompt text.
  docs/                The reasoning behind the design. Read this for the "why".
  README.md            This file.
```

## The mindset

Start simple. Fill in the interview, let the folders sit mostly empty, and add real notes as you go. The second brain grows naturally from actual use, one saved thing at a time. Do not try to make it perfect on day one. A small, honest second brain that you actually feed beats a big, tidy one you never touch.

## Learn more

- **docs/design-decisions.md** for the why behind the structure and the choices made.
- **prompts/onboarding-interview.md** for the interview questions used during setup.
- **Obsidian** is the free app that gives you the visual layer. Download it at obsidian.md.

## Credits

Maintained by Silver AI Consulting. The structure is inspired by widely-shared second-brain setups, adapted into a plug-and-play template for Claude.
