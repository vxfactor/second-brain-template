Business mode only. If you work solo, you can delete this whole folder.

This folder holds one self-contained workspace per team member. Route a person's identity, daily notes, and tasks into their own profile. Information flows up from profiles to team-level views, never down.

## Profile layout

Each person lives at `Team/{name}/` with these folders:

| Folder or file | Holds |
|---|---|
| `{Name}.md` | Their role, responsibilities, working style |
| `Daily/` | Their daily notes (`YYYY-MM-DD.md`), the source of truth for their activity |
| `tasks/` | Their task list (`Tasks.md`) |

## Session scoping

When a session is about one person, write that session's output into that person's profile folders, not into the shared root `Daily/`. A person's daily notes go to `Team/{name}/Daily/YYYY-MM-DD.md`; their tasks go to `Team/{name}/tasks/Tasks.md`.

## What goes where

| Content | Route to |
|---|---|
| A person's profile, role, style | `Team/{name}/{Name}.md` |
| A person's daily notes | `Team/{name}/Daily/YYYY-MM-DD.md` |
| A person's tasks | `Team/{name}/tasks/Tasks.md` |
| Team roster, roles, agreements | `Team/team.md` |

Why: keeping each person's work inside their own profile stops one person's notes from overwriting another's, and lets team-level views be built up cleanly from the parts.
