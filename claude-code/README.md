# Second Brain Template: Claude Code Flavor

This is the terminal (Claude Code) way to set up your second brain. You copy the template files into a folder, drop in one setup skill, then run `/second-brain-setup` and answer a short interview. Same vault and same folders as the Cowork flavor. Only the install and the interview delivery differ.

Pick this flavor if you are comfortable in a terminal and want update runs that can fire on their own (see Scheduling below). If you would rather not touch a terminal, use the Cowork flavor instead.

## What you need first

- **Claude Code** installed and working in your terminal. If `claude` runs, you are set.
- **Obsidian** (free) if you want the visual layer. Download it at obsidian.md. Optional, but recommended.
- This repo, cloned or downloaded to your machine.

## Install

Run these steps once. Placeholders like `~/second-brain` are just example paths, use whatever you like.

### 1. Get the repo

Clone or download this repo to your machine.

```bash
git clone <repo-url> second-brain-template
```

Why: you need the `vault-template/` folder and the setup skill from it. You will copy pieces of it into your own vault folder next.

### 2. Create a folder for your vault

```bash
mkdir ~/second-brain
```

Why: your second brain lives in its own folder, separate from this template repo, so it is yours to keep, back up, and open in Obsidian.

### 3. Copy the template into your vault

Copy the **contents** of `vault-template/` into your new folder.

```bash
cp -R second-brain-template/vault-template/. ~/second-brain/
```

This gives you the folders, the `CLAUDE.md` routing files, and the empty Context scaffolds. Why: the setup skill assumes this structure is already there. It verifies and fills it, it does not carry its own copy.

### 4. Pick your mode

- **Solo** (founders, freelancers, consultants): keep `CLAUDE.md` as it is. Nothing to do.
- **Business** (a company with departments and a team): rename the business variant so it becomes the active map.

```bash
# Business mode only:
mv ~/second-brain/CLAUDE.business.md ~/second-brain/CLAUDE.md
```

Why: `CLAUDE.md` is the file Claude Code auto-loads every session. Whichever one is named `CLAUDE.md` decides how the vault behaves. Solo mode ships as the default, so business users swap in the business map.

### 5. Drop in the setup skill

Copy the setup skill into your vault's `.claude/skills/`.

```bash
mkdir -p ~/second-brain/.claude/skills
cp -R second-brain-template/claude-code/.claude/skills/second-brain-setup ~/second-brain/.claude/skills/
```

Why: Claude Code discovers skills inside `.claude/skills/` in the folder you are working in. This is what makes `/second-brain-setup` available.

### 6. Run the setup

Open a terminal in your vault folder and start Claude Code, then run the setup skill.

```bash
cd ~/second-brain
claude
```

Then, inside Claude Code:

```
/second-brain-setup
```

The skill verifies the structure, then runs the interview: 12 short categories about you and your work. You can answer in one big paste, or category by category. Tip: use voice dictation (phone or Mac dictation, or Whisper), talk for a couple of minutes per topic, and paste the transcript. Talking is faster and more honest than typing. You can also paste links (a LinkedIn profile, an About page) or file paths (a brand guide PDF), and the skill will read them. Leave a category blank to skip it. Why: these answers are what fill your context files, so the assistant knows your world on day one instead of starting blank.

### 7. Open it in Obsidian (optional but recommended)

In Obsidian: **Open folder as vault**, then choose `~/second-brain`. Why: Obsidian gives you the visual layer to browse, link, and read everything as normal markdown notes. Nothing about the setup requires Obsidian, it just makes the vault nicer to live in.

## Scheduling a daily update (later)

Once your vault is in use, you can have Claude Code refresh it on a schedule instead of by hand. The recurring prompt lives at `prompts/daily-operator.md`. Two ways to run it on a timer:

- **Cloud routines**: schedule the daily-operator prompt as a Claude Code routine so it runs in the cloud on a cron schedule, even when your computer is closed.
- **A cron job**: on your own machine, run Claude Code against the daily-operator prompt on a cron schedule. This only fires while the machine is on.

Why Claude Code and not the Cowork flavor for this: these runs can fire on their own, without the app being open. That is the main reason to pick this flavor.

## What each folder is for

Your vault has one home for every kind of information. The routing is spelled out in the root `CLAUDE.md` and in each folder's own `CLAUDE.md`. In short: who you are and how you work goes in `Context/`, one folder per active project under `Projects/`, meetings and market and decisions under `Intelligence/`, reusable prompts and templates under `Resources/`, skill-specific notes under `Skills/`, and a short daily log under `Daily/`.

## The mindset

Start simple. Fill in the interview, let most folders sit near-empty, and add real notes as you go. A small, honest second brain you actually feed beats a big, tidy one you never touch. Read `docs/design-decisions.md` in the repo root for the reasoning behind the structure.

---

Maintained by Silver AI Consulting.
