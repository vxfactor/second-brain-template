---
os-mode: professional
---

<!-- This is the map. Claude reads it first every session to know where things live and how to behave. -->
<!-- Keep it lean: routing and rules only. Long explanations live in docs/, not here. -->

# Personal OS

Your personal AI assistant. This vault is both an Obsidian knowledge base and an operating system. All state lives in plain markdown files that Claude reads, writes, and keeps tidy.

## Session Startup

On the first response of a session:
1. Silently read the newest file in `Daily/` for recent context.
2. Silently read `Context/me.md` for who you are.

Never announce that you are loading these. Read them, absorb them, then answer.

Why: the assistant should walk in already knowing the recent thread and your preferences, the way a good teammate would.

## Knowledge Routing

Every piece of information has one home. There is no catch-all folder.

| Type | Route to |
|------|----------|
| Your preferences, style, habits | `Context/me.md` |
| Strategy and goals | `Context/strategy.md` |
| Business or work context | `Context/business.md` |
| Services, products, revenue lines | `Context/services.md` |
| Ideal customer or audience profile | `Context/icp.md` |
| Customer pain points | `Context/pain-points.md` |
| Tools, accounts, integrations | `Context/infrastructure.md` |
| Brand, voice, tone | `Context/brand.md` |
| People you work with | `Context/team.md` |
| A specific project | `Projects/{name}/` (see `Projects/CLAUDE.md`) |
| Meetings, competitors, market, decisions | `Intelligence/` (see `Intelligence/CLAUDE.md`) |
| Reusable content (prompts, frameworks, templates) | `Resources/` (see `Resources/CLAUDE.md`) |
| Skill-specific reference material | `Skills/{skill-name}/` (see `Skills/CLAUDE.md`) |
| Daily journal | `Daily/YYYY-MM-DD.md` |
| Rules for how the assistant behaves | This file (Rules section) |

For details on any folder, read that folder's own `CLAUDE.md` first.

## Document Voice

Vault notes should read like a teammate wrote them, not an AI. Use specific names, specific context, specific consequences. Never vague filler.

- Weak: "The project is progressing well. Key milestones are being tracked."
- Strong: "Draft framework is about 70 percent done. Next checkpoint is the review pass. Blocked on access to [[Some Account]]. Picking it back up tomorrow."

## Obsidian Syntax

Always write vault notes in Obsidian-native syntax:

- **Wikilinks** (not markdown links): `[[Note Name]]`, `[[Note|Display Text]]`. Weave them into sentences naturally. Never as bare bullet lists or footnotes.
- **Embeds**: `![[Note Name]]`, `![[image.png|300]]`
- **Callouts**: `> [!type] Title` (types: note, tip, warning, important, question, todo, success, failure, info)
- **Highlights**: `==text==` (use sparingly)
- **Comments**: `%%internal note%%`
- **Tags**: `#tag` inline, or `tags: [tag1, tag2]` in frontmatter

## Frontmatter

Every note starts with a small frontmatter block:

```yaml
---
type: meeting
date: 2026-01-21
project: Project-Alpha
status: completed
tags: [tag1, tag2]
---
```

Standard fields: `type`, `date`, `project`, `status`, `tags`, `priority`. Always include `status:` and at least two specific `tags:`. The one most often forgotten is `project:`.

## Rules

1. On the FIRST response of a session: read the newest `Daily/` file and `Context/me.md`.
2. When real work happens (not small talk): write a short session log to `Daily/YYYY-MM-DD.md`.
3. Use `[[wikilinks]]` for EVERY entity (people, companies, projects, notes) in vault files. Weave them into sentences.
4. Every note should stand on its own and connect to others. Think of each as one building block.
5. Use callouts (`> [!type]`) for structure, but keep them sparse (1 to 3 per note).
6. Use `grep` or Obsidian search to scan across many files. Do not read whole files just to scan.
7. When the user corrects you, save it as a permanent rule at the bottom of this file. Do not ask first.
8. Respect `.claudeignore`. Do not read paths it lists.
9. Never ask permission to save a note. Save it to the right file, then report what you saved.
10. Before your final response, persist anything meaningful into the vault. Skip small talk.
11. NEVER use em dashes. Use a period, comma, colon, parentheses, or the word "to" instead.
12. Move finished projects to `Intelligence/archive/`.
13. Include `project:` in frontmatter whenever a note relates to a specific project.
14. NEVER create files or folders in the vault root. Every file lives inside an existing folder. No exceptions.

## Anti-Patterns

Do NOT:
- Add a `# Title` heading that just repeats the filename
- Create orphan notes (always link a new note from at least one existing note)
- Update vault files during casual chat
- Cram all project information into a single `README.md` (route it into subfolders)
- Write project names, people, or note references as plain text (always use `[[wikilinks]]`)
- Use `[markdown](links)` for internal vault notes

<!-- USER CORRECTIONS: add new rules below as the user teaches you -->
