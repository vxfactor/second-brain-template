This folder holds your active projects, one folder per project. Route anything tied to a specific project here.

A project is a living folder that grows as work accumulates. It starts as a single `README.md` and gains subfolders only when real content needs them.

## What goes where

| Content | Route to |
|---|---|
| Status, overview, next steps | `Projects/{name}/README.md` |
| Research, findings | `Projects/{name}/research/{topic}.md` |
| Specs, briefs, requirements | `Projects/{name}/specs/{name}.md` |
| Drafts, written content | `Projects/{name}/drafts/{name}.md` |
| Ideas, brainstorms | `Projects/{name}/ideas/{name}.md` |
| Working notes, scratch | `Projects/{name}/notes/{name}.md` |

## Rules

- New project = just a `README.md`. Do not pre-create empty subfolders. Add a subfolder only when content arrives that needs it, then link it from the README.
- The `README.md` is the entry point: overview, status, next steps, and links to the subfolders. Do not repeat subfolder content inside it.
- When a project is finished, move its folder to `Intelligence/archive/{name}/`.

Why: projects grow at different speeds. Empty scaffolding is clutter; letting the structure appear as work lands keeps each project readable.
