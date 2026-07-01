# Second Brain Setup (Cowork edition)

A second brain is a set of plain markdown files that hold everything Claude should know about you and your work: who you are, what you sell, who you sell to, your active projects, and your voice. Once it exists, Claude reads from it every time you work, so you stop repeating yourself.

This is the **Cowork** version. Cowork is the Claude desktop and web app. Here you install the setup skill as a plugin, then point it at an empty folder and let it build the vault.

If you use the terminal instead of the desktop app, use the `claude-code` version in this repo.

## What you get

- A folder structure for your notes (Context, Projects, Daily, Intelligence, Resources, Skills, and more).
- A `CLAUDE.md` file in each folder that tells Claude what belongs where.
- Fill-in Context templates for your bio, business, customer, brand, and strategy.
- A guided interview that fills those templates with your real answers.

Two modes:
- **Solo** blends work and personal life. Best for solo founders, freelancers, and consultants.
- **Business** adds departments, team profiles, and processes. Best for companies and teams.

## Install and run

### 1. Zip the plugin

Zip the `cowork/` folder (the folder this README is in). You now have a `.zip` file.

Why: Cowork installs plugins from a zip. The zip needs to contain the `.claude-plugin/` folder and the `skills/` folder, which is exactly what `cowork/` holds.

### 2. Upload it to Cowork

1. Open Cowork.
2. Go to **Customize**, then **Plugins**.
3. Choose **Create plugin**, then **upload** your zip.

The plugin appears under its own tab in your plugin list.

Why: uploading registers the `/second-brain-setup` skill so you can run it in any chat.

### 3. Make an empty folder for your second brain

Create a new, empty folder on your computer, for example `My Second Brain`. In the chat, **attach that folder**.

Why: the setup skill builds the vault inside the folder you attach. Starting empty keeps your files clean and avoids mixing the vault with anything else.

### 4. Run the setup

In the chat, run:

```
/second-brain-setup
```

It will:
1. Ask you to pick Solo or Business.
2. Build the folders and write all the `CLAUDE.md` files. No input needed here.
3. Walk you through three short forms (twelve categories) so it can personalize your vault.

For the forms, the fastest way to fill a box is to talk, not type. Open dictation on your phone or computer, ramble for a couple of minutes, and paste the transcript. You can also paste links (an About page, a LinkedIn profile, a Notion page) or file paths (a brand guide PDF). Leave any box blank to skip it.

Why: the interview is what turns generic templates into real notes about you. The more you give it, the less generic your vault is on day one.

### 5. Open the folder in Obsidian

Download Obsidian (it is free). Open it, choose **Open folder as vault**, and pick your second-brain folder.

Why: Obsidian is a clean, free way to read and edit your notes, follow the links between them, and see the whole vault at a glance. The files are plain markdown, so they stay yours and work in any editor.

## Keeping it fresh

You can add context anytime. Just tell Claude in a chat ("update my brand notes with this") and it edits the right file for you.

To refresh things on a schedule, use Cowork **scheduled tasks**. Note that scheduled tasks only run while the Cowork app is open. If you want updates to run even when your computer is closed, use the `claude-code` version, which supports cloud routines.

---

Maintained by Silver AI Consulting.
