This folder holds your daily notes, one file per day. Route the running log of a day here: what you did, what you decided, what is still open.

## Naming and format

- One file per day, named `YYYY-MM-DD.md`.
- Start each note with this frontmatter:

```yaml
---
type: daily-note
date: YYYY-MM-DD
---
```

## What goes where

| Content | Route to |
|---|---|
| Today's log, notes, decisions | `Daily/YYYY-MM-DD.md` (today's file) |
| A task that belongs to a project | the project's folder in `Projects/`, and link it |
| A durable fact worth keeping | the right `Context/` or `Resources/` file, and link it |

## Rules

- Keep daily notes short. They are a log, not a filing cabinet. Move anything that outlives the day into its proper home and link back to it.
- Use `[[wikilinks]]` to connect a day's note to the projects and notes it touches.

Why: daily notes capture the moment. The vault stays useful when lasting knowledge graduates out of the daily log into Context, Projects, or Resources.
