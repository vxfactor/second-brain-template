Business mode only. If you work solo, you can delete this whole folder.

This folder holds one structured folder per department. Route department-level info (who is on it, its goals, its own procedures) here.

## Layout

```
Departments/{dept-name}/
  README.md    -- Team, goals, links to that department's procedures
  sops/        -- Procedures that belong to this department only
```

## What goes where

| Content | Route to |
|---|---|
| Department team, goals, overview | `Departments/{name}/README.md` |
| A procedure specific to one department | `Departments/{name}/sops/{name}.md` |
| A procedure that spans the whole org | `Intelligence/processes/` instead |

## Rules

- Add `department:` to a note's frontmatter when it belongs to a specific department.
- Keep department-specific procedures here. Org-wide procedures live in `Intelligence/processes/`.

Why: departments only exist once more than one person is involved. Solo operators have no use for this split, so it is safe to remove.
