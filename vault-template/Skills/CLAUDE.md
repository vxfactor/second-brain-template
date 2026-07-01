This folder holds your notes and customizations for individual skills. Route skill-specific preferences and reference material here, one subfolder per skill.

Skills read from this folder at runtime, so what you put here shapes how a skill behaves for you.

## Layout

```
Skills/{skill-name}/
  notes.md          -- Your voice, preferences, and guidance for this skill
  strategy.md       -- Your high-level approach for this skill
  references/
    {topic}.md      -- Examples, templates, deeper context
```

## Rules

- One folder per skill. The folder name matches the skill's slug (kebab-case).
- `notes.md` is short, in your own voice: the things you want the skill to always respect.
- `references/` holds examples and longer material the skill loads only when it needs them.
- Do not copy a skill's own instructions here. This folder is for *your* customization, not a copy of the skill.

Why: skills ship generic. This folder is where you teach a skill your taste, so its output sounds like you without editing the skill itself.
