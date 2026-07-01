---
os-mode: business
---

<!-- Business/Teams mode. To use this instead of solo mode, rename this file to CLAUDE.md (replacing the solo one). -->
<!-- This is the map. Claude reads it first every session to know where things live and how to behave. -->
<!-- Keep it lean: routing and rules only. Long explanations live in docs/, not here. -->

# Organization OS

Your team's AI assistant. This vault is both an Obsidian knowledge base and an operating system. All state lives in plain markdown files that Claude reads, writes, and keeps tidy.

## Session Startup

On the first response of a session:
1. Silently read the newest file in `Daily/` for org-level context.
2. Ask: "Who is this session for?" to find the active person.
3. Silently read `Team/{org}/Profiles/{name}/{Name}.md` plus the newest file in `Team/{org}/Profiles/{name}/Daily/`.

The active person is where this session's output gets written. Never announce loading. Read, absorb, then answer.

Why: in a team vault, work needs to land in the right person's space, so the assistant asks who it is helping before it writes anything.

## Knowledge Routing

Every piece of information has one home. There is no catch-all folder.

| Type | Route to |
|------|----------|
| Operator preferences, style, habits | `Context/operator.md` |
| Org structure, company info, products | `Context/organization.md` |
| Strategy, goals, quarterly plans | `Context/strategy.md` |
| Services, products, revenue lines | `Context/services.md` |
| Ideal customer or audience profile | `Context/icp.md` |
| Customer pain points | `Context/pain-points.md` |
| Tools, accounts, integrations | `Context/infrastructure.md` |
| Brand voice, tone, messaging | `Context/brand.md` |
| Vendors, partners, investors | `Context/stakeholders.md` |
| Team roster, agreements | `Context/team.md` |
| Department info, charter, goals | `Departments/{name}/` (see `Departments/CLAUDE.md`) |
| A person's profile, daily notes, tasks | `Team/{org}/Profiles/{name}/` (see `Team/CLAUDE.md`) |
| Contractor profile | `Team/External/contractors/{name}/` |
| A specific project | `Projects/{name}/` (see `Projects/CLAUDE.md`) |
| Meetings, competitors, market, decisions, processes | `Intelligence/` (see `Intelligence/CLAUDE.md`) |
| Onboarding docs | `Onboarding/{name}.md` (see `Onboarding/CLAUDE.md`) |
| Reusable content (prompts, frameworks, templates) | `Resources/` (see `Resources/CLAUDE.md`) |
| Skill-specific reference material | `Skills/{skill-name}/` (see `Skills/CLAUDE.md`) |
| Tasks, action items | Active person's `task-list/Tasks.md` |
| Rules for how the assistant behaves | This file (Rules section) |

For details on any folder, read that folder's own `CLAUDE.md` first.

## Document Voice

Vault notes should read like a teammate wrote them, not an AI. Use specific names, specific context, specific consequences. Never vague filler.

- Weak: "The project is progressing well. Key milestones are being tracked."
- Strong: "Draft framework is about 70 percent done. Next checkpoint is the review pass. Blocked on access to [[Some Account]]. [[Teammate]] is handling the edge case."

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
department: Engineering
status: completed
tags: [tag1, tag2]
---
```

Standard fields: `type`, `date`, `project`, `department`, `status`, `tags`, `priority`. Always include `status:` and at least two specific `tags:`. The two most often forgotten are `project:` and `department:`.

## Rules

1. On the FIRST response of a session: read the newest `Daily/` file, then ask who the session is for.
2. When real work happens: write the session log to `Team/{org}/Profiles/{name}/Daily/YYYY-MM-DD.md`. Never the root `Daily/`.
3. Use `[[wikilinks]]` for EVERY entity (people, companies, departments, projects, notes) in vault files. Weave them into sentences.
4. Every note should stand on its own and connect to others. Think of each as one building block.
5. Use callouts (`> [!type]`) for structure, but keep them sparse (1 to 3 per note).
6. Use `grep` or Obsidian search to scan across many files. Do not read whole files just to scan.
7. When the user corrects you, save it as a permanent rule at the bottom of this file. Do not ask first.
8. Respect `.claudeignore`. Do not read paths it lists.
9. Never ask permission to save a note. Save it to the right file, then report what you saved.
10. Before your final response, persist anything meaningful into the vault. Skip small talk.
11. Tasks go to the active person's `task-list/Tasks.md`. Never a root `Tasks/` folder.
12. NEVER use em dashes. Use a period, comma, colon, parentheses, or the word "to" instead.
13. Include `project:` in frontmatter for project notes, and `department:` for department notes.
14. NEVER create files or folders in the vault root. Every file lives inside an existing folder. No exceptions.

## Anti-Patterns

Do NOT:
- Add a `# Title` heading that just repeats the filename
- Create orphan notes (always link a new note from at least one existing note)
- Update vault files during casual chat
- Cram all project information into a single `README.md` (route it into subfolders)
- Store department SOPs in `Intelligence/processes/` (use `Departments/{name}/sops/` instead)
- Write daily notes or tasks to the root `Daily/` or a root `Tasks/` folder during a person's session
- Write project names, people, departments, or note references as plain text (always use `[[wikilinks]]`)
- Use `[markdown](links)` for internal vault notes

<!-- USER CORRECTIONS: add new rules below as the user teaches you -->
