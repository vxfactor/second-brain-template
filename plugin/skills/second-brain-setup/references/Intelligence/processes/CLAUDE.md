Business mode only. If you work solo, you can delete this folder.

This folder holds org-wide procedures: the repeatable "how we do X" documents that span the whole organization. Route cross-cutting playbooks here.

## What belongs here

- Processes that touch more than one department
- Org-wide playbooks (for example: hiring, security review, incident response)
- Policy and compliance procedures

## What does not belong here

| Content | Route to instead |
|---|---|
| A procedure for one department | `Departments/{name}/sops/` |
| A one-off, project-specific process | the project's folder in `Projects/` |

## Rules

- Each procedure is a standalone file with clear ownership and a last-reviewed date in its frontmatter.
- Link to the people responsible with `[[wikilinks]]`.

```yaml
---
type: process
scope: org-wide
owner: [name]
last_reviewed: YYYY-MM-DD
status: active
---
```

Why: org-wide procedures are shared by everyone, so they need one home separate from department and project work. Solo operators have no org-wide layer, so this folder is safe to remove.
