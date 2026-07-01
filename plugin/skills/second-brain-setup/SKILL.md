---
name: second-brain-setup
description: Scaffold a personal second-brain vault in Obsidian and run a guided onboarding so the assistant knows your world from day one. Works in both Claude Cowork and Claude Code. Creates the folder structure, writes every CLAUDE.md routing file plus .claudeignore and .gitignore, then interviews you across 12 categories. In Cowork the interview is delivered as rich forms; in Claude Code (or plain chat) the same 12 categories come as a plain-text brain dump. Two modes, Solo (default) and Business. Use when the user says "set up my second brain", "bootstrap the vault", "run onboarding", or runs /second-brain:second-brain-setup.
---

# Second Brain Setup and Onboarding

Run this when the user wants to set up their second brain, bootstrap the vault, or run onboarding. It works in both Claude Cowork and Claude Code.

- In **Cowork**, it runs against the empty folder the user attached to the chat. That folder is the vault root.
- In **Claude Code** (or plain chat), it runs against the working directory, or a folder the user names. That folder is the vault root.

Three phases:
- **Phase 0**: pick a mode (Solo or Business).
- **Phase A**: build the folder structure and write every system file.
- **Phase B**: interview the user and personalize the vault. The delivery adapts to the environment.

## Before you start: pre-flight check

Look for a `CLAUDE.md` file in the vault root only. Do not search subfolders or parent folders.

- **If it exists**: the vault is already set up. Ask the user to pick one:
  - **Re-run the interview**: keep the structure, refresh the Context files from new answers.
  - **Full reset**: delete everything and start over. Confirm twice before deleting anything.
  - **Cancel**: do nothing.
- **If it does not exist**: run the full setup (Phase 0, then A, then B).

Why: a `CLAUDE.md` in the root is the signal that a vault was already built here. Checking only the root avoids a false match from some unrelated file deeper in the tree.

## Resolving reference paths

Every `references/<file>` mentioned below lives in the `references/` folder next to this SKILL.md, not in the vault. Two rules:

- **Read from** `references/<file>`: resolve relative to this SKILL.md.
- **Write to** `./<Folder>/CLAUDE.md`: resolve relative to the vault root.

If the Read tool cannot open a `references/` path directly, find the folder once and reuse that path prefix for the rest of the run:

```bash
find / -type d -path '*/second-brain-setup/references' 2>/dev/null | head -1
```

---

## Phase 0: pick a mode

Ask with AskUserQuestion. Use these exact values:

- Question: `Which second brain do you want?`
- Option 1 label: `Solo (Professional)` description: `Blends work and personal life. Best for solo founders, freelancers, and consultants.`
- Option 2 label: `Business (Teams)` description: `Adds departments, team profiles, and processes. Best for companies and teams.`

Always pass both `label` and `description`. Never leave `description` empty. Why: the description is the only thing that tells the user what each mode means.

Accept any clear signal ("solo", "freelancer", "business", "team", "company"). If the user skips or is unsure, default to **Solo**.

Mode mapping (written into the root `CLAUDE.md` frontmatter as `mode:`):
- Solo (Professional) becomes `mode: solo`
- Business (Teams) becomes `mode: business`

---

## Phase A: build the vault

No user input in this phase. Build the folders, then write the files.

### A.1 Create folders

All modes share this base:

```bash
mkdir -p Context Projects Daily Resources Skills
mkdir -p Intelligence/meetings/client-calls
mkdir -p Intelligence/meetings/general
mkdir -p Intelligence/competitors
mkdir -p Intelligence/market
mkdir -p Intelligence/decisions
mkdir -p Intelligence/archive
```

**Business mode** also adds:

```bash
mkdir -p Intelligence/meetings/one-on-ones
mkdir -p Intelligence/meetings/all-hands
mkdir -p Intelligence/processes
mkdir -p Departments
mkdir -p Team
mkdir -p Onboarding
mkdir -p Resources/templates
```

`Team/` starts empty. Per-person profile folders get scaffolded in Phase B once the interview names real people.

### A.2 Write the system files

Read each reference file and write it to the matching path in the vault. The reference file holds the full content.

All modes, shared files:

| Read | Write to |
|---|---|
| `references/.claudeignore` | `./.claudeignore` |
| `references/.gitignore` | `./.gitignore` |

Root routing file (mode-specific):

| Mode | Read | Write to |
|---|---|---|
| Solo | `references/CLAUDE.md` | `./CLAUDE.md` |
| Business | `references/CLAUDE.business.md` | `./CLAUDE.md` |

Per-folder routing files. Every major folder gets its own `CLAUDE.md` so the assistant knows what belongs where:

| Mode | Read | Write to |
|---|---|---|
| Both | `references/Context/CLAUDE.md` | `./Context/CLAUDE.md` |
| Both | `references/Projects/CLAUDE.md` | `./Projects/CLAUDE.md` |
| Both | `references/Daily/CLAUDE.md` | `./Daily/CLAUDE.md` |
| Both | `references/Intelligence/CLAUDE.md` | `./Intelligence/CLAUDE.md` |
| Both | `references/Resources/CLAUDE.md` | `./Resources/CLAUDE.md` |
| Both | `references/Skills/CLAUDE.md` | `./Skills/CLAUDE.md` |
| Business | `references/Departments/CLAUDE.md` | `./Departments/CLAUDE.md` |
| Business | `references/Team/CLAUDE.md` | `./Team/CLAUDE.md` |
| Business | `references/Onboarding/CLAUDE.md` | `./Onboarding/CLAUDE.md` |

For each row that applies to the chosen mode: read the reference, write it to the vault path.

### A.3 Drop in the Context scaffolds

Copy the Context scaffold files. These are fill-in templates. The user replaces the placeholders in Phase B, or you fill them from the interview answers.

**Solo mode:**

| Read | Write to |
|---|---|
| `references/Context/me.md` | `./Context/me.md` |
| `references/Context/business.md` | `./Context/business.md` |
| `references/Context/brand.md` | `./Context/brand.md` |
| `references/Context/icp.md` | `./Context/icp.md` |
| `references/Context/strategy.md` | `./Context/strategy.md` |

**Business mode:**

| Read | Write to |
|---|---|
| `references/Context/operator.md` | `./Context/operator.md` |
| `references/Context/organization.md` | `./Context/organization.md` |
| `references/Context/team.md` | `./Context/team.md` |
| `references/Context/brand.md` | `./Context/brand.md` |
| `references/Context/icp.md` | `./Context/icp.md` |
| `references/Context/strategy.md` | `./Context/strategy.md` |

### A.4 Confirm the build

Tell the user, in a few plain lines:
- The vault structure is ready in the chosen mode.
- The main folders that were created.
- Recommend opening this folder in Obsidian later (Open folder as vault).
- `Resources/` is for prompts, frameworks, swipe files, and templates.
- Now move on to personalizing it.

Then go to Phase B.

---

## Phase B: guided brain dump

This is a guided brain dump across **12 categories** of the user's life and work. The bullets inside each category are inspiration, not a checklist. The user riffs on whatever lands.

The pitch to the user: sit down for an hour, pour a beer, and brain dump. It is not only to make the assistant feel personal on day one. It is a useful exercise on its own.

### Detect your environment (do this first)

Check whether the tool `mcp__visualize__show_widget` is available to you in this session.

- **If `mcp__visualize__show_widget` is available**: you are in Claude Cowork. Deliver the interview as **3 rich HTML forms**. Follow **B-Cowork** below.
- **If it is not available**: you are in Claude Code or plain chat. Deliver the same 12 categories as a **plain-text brain dump**. Follow **B-Text** below.

Either way, the 12 categories are identical. Only the delivery changes. Use AskUserQuestion only for the Phase 0 mode selection, never for the brain dump itself.

### How the user can answer each category (both environments)

For any category, the user can:
1. **Paste a dictation transcript.** Open phone or computer dictation (Whisper works well), ramble for two to five minutes, paste the text. Tell the user out loud: the fastest way to fill a category is to talk, not type.
2. **Paste links.** A website, an About page, a LinkedIn profile, a Notion page, a Google Doc.
3. **Paste file paths.** A path to a PDF, a brand guide, a slide export.
4. **Type long-form.**

Two kinds of knowledge: what lives in your head (dictate it) and what already lives online or in a file (paste the link or path). Mix freely. Leave a category blank to skip it.

### Ingesting answers (both environments)

For each category the user fills in:
1. Brain-dump text: if non-empty, keep the raw text tagged by category. Do not paraphrase.
2. Links or paths: split on newlines. For each line, an http(s) URL gets fetched with WebFetch; a file path gets read; a folder path gets listed then each file read.

Merge everything into a working corpus tagged by category before you build.

---

### B-Cowork: the 3-form path

The 12 categories arrive as **3 rich forms with 4 categories each**.

#### The form tool: mcp__visualize__show_widget

Each of the 3 forms is one call to `mcp__visualize__show_widget`. Fields:

| Field | Purpose |
|---|---|
| `title` | Internal id for the form, for example `sb_setup_form_1` |
| `loading_messages` | A few short strings shown while the form renders |
| `widget_code` | The raw HTML for the form |

The user fills the form and submits. The submitted values come back as the tool result. Then fire the next form.

#### One orienting message before Form 1

Send this (or close to it), no tool call yet:

> Three short forms, four categories each. Twelve categories total. This is not a quiz. It is a guided brain dump.
>
> Each category has a brain-dump box and a links or file-paths box. Use either or both. Riff on the bullet prompts, you do not have to hit every one. Leave a category blank to skip it.
>
> The fastest way to fill a box is to talk, not type: open dictation on your phone or computer, ramble for a couple of minutes, paste the transcript. Or paste a link: an About page, a LinkedIn profile, a Notion page, a brand guide PDF. The more you give me, the less generic your vault is on day one.
>
> Sit down for an hour. Pour a beer. This is worth it. Submit each form when you are ready. Type "skip all" anytime to jump to defaults.

#### Form HTML shape

Each form is one `<form class="elicit">` with a header and four category blocks. Each category block has a label, the inspiration bullets, a brain-dump textarea, and a links or paths textarea. Per category:

```html
<div class="elicit-group">
  <label class="elicit-question">{N}/12 - {Category name}</label>
  <div class="elicit-bullets" style="font-size:13px; color:var(--color-text-secondary); margin:8px 0">
    <ul style="margin:0; padding-left:18px">
      <li>{inspiration bullet 1}</li>
      <li>{inspiration bullet 2}</li>
      <li>{inspiration bullet 3}</li>
    </ul>
    <p style="margin-top:6px; font-style:italic">Brain dump in the box below, or paste links and file paths. Either or both. Leave blank to skip.</p>
  </div>
  <textarea class="elicit-textarea" name="cat{N}_braindump" rows="6"
    style="width:100%; border-radius:10px; padding:10px; border:1px solid var(--color-border-subtle); font-family:inherit; font-size:13px; margin-bottom:8px"
    placeholder="Brain dump. Paste a dictation transcript, or type long-form."></textarea>
  <textarea class="elicit-textarea" name="cat{N}_links" rows="2"
    style="width:100%; border-radius:10px; padding:10px; border:1px solid var(--color-border-subtle); font-family:inherit; font-size:13px"
    placeholder="Links and file paths, one per line."></textarea>
</div>
```

Header at the top of the form:

```html
<div class="elicit-header"><span>{Form title}</span></div>
<div class="elicit-body">
  <!-- four elicit-group blocks -->
</div>
```

#### Reading a submission

The result maps each input name to its value:
- `cat{N}_braindump` is a string (the typed text or transcript).
- `cat{N}_links` is a string (one URL or path per line).

A category is skipped only when both boxes are empty. Ingest per the "Ingesting answers" rules above, then fire the next form. No commentary between forms.

---

### B-Text: the plain-text path

There is no form tool here, so run the interview in plain chat. Deliver the **same 12 categories** grouped into the same three sets of four.

#### One orienting message before you start

Send this (or close to it):

> Let's fill your vault. Twelve categories about you and your work, in three short sets of four. This is not a quiz. It is a guided brain dump.
>
> The fastest way to answer is to talk, not type: open dictation on your phone or computer (Whisper works well), ramble for a couple of minutes per category, then paste the transcript here. You can also paste links (an About page, a LinkedIn profile, a Notion page) or file paths (a brand guide PDF, a slide export). Type long-form if you prefer.
>
> Two ways to do this, your call:
> - One big paste: dump everything you want me to know in one message, roughly in category order. I will sort it.
> - Category by category: I list a set of four, you answer what lands, we move to the next set.
>
> Riff on the prompts, you do not have to hit every one. Skip any category. Say "skip all" anytime to build with defaults.

Then ask the user which way they want to go. If they just start pasting, take it.

#### Running it category by category

List one set of four categories at a time as plain text: the number, the category name, and its inspiration bullets. Then wait for the user's reply. Ingest their answer per the "Ingesting answers" rules, then list the next set. Cover all 12, then build.

Do not use AskUserQuestion for the brain dump. It is for the mode choice only. The brain dump is free-form pasted text, links, and paths.

#### Running it as one big paste

If the user pastes everything at once, split their text across the 12 categories yourself as best you can, fetch any links, read any paths, and build. Ask a short follow-up only if a whole set of four came back empty and the user did not say "skip all".

---

### Solo mode: the 12 categories

Same content in both environments. Three sets of four.

**Set 1, "You and business"** (Cowork title `sb_setup_form_1`):

**1. You.** Name, role, location, industry. When you do your best work. How you would want a respected peer to introduce you. Five words that describe you.

**2. Your origin and point of view.** Why you started what you are doing. A belief you hold even when it is unpopular. The big idea your work is built on. What you are fighting against: a category, a behavior, a status quo.

**3. What you sell.** One paragraph per revenue line: name, what it does, who it is for, stage. Rough revenue baseline if it applies. How each one came to exist.

**4. The promise.** The one to three problems you solve. For each: do customers know they have it, or do you teach them? Value proposition in one sentence. The promise or guarantee. Why customers actually pick you, in their words if you have heard them.

**Set 2, "Customer and brand"** (Cowork title `sb_setup_form_2`):

**5. The customer.** Title, role, industry, responsibilities. Their day and the tools they live in. The words they use for their problem. The outcome they want. What triggers the search. How long they take to decide. Three to five real examples (names, profiles, or companies).

**6. Your voice and look.** Tone words that fit (direct, warm, dry, technical, playful). Phrases you use. Words you would never use. Topics you love, topics you avoid in public. Colors, fonts, taglines if you have them. Or paste a writing sample and I will pull the voice from it.

**7. Your positioning.** The enemy you are fighting. How you solve the problem differently from the obvious alternatives. Three or four messages you want tied to your name.

**8. This year's priorities.** One to three outcomes with a number attached. The why behind each. What you are saying no to in order to focus.

**Set 3, "How you operate"** (Cowork title `sb_setup_form_3`):

**9. Active projects.** For each: name, one-line purpose, status, deadline. Who else is involved.

**10. The people you work with.** Team, contractors, key contacts. For each: name, role, how you work together. Skip if fully solo.

**11. Your stack.** Tools across communication, meetings, CRM, content, finance, dev, automation. Where the truth lives for each workflow (where deals live, where decisions live, where writing happens, where the calendar lives).

**12. Drains and workflows to automate.** Top one or two painful, repetitive workflows. Use: when X happens, I do Y, it takes Z, output is W, what I want is V. What is draining your attention right now.

---

### Business mode: the 12 categories

Same content in both environments. Three sets of four.

**Set 1, "You and company"** (Cowork title `sb_setup_form_1`):

**1. You, as operator.** Name, title, department, who you report to. What you can sign off alone. Location and working style. What is draining your attention.

**2. The company.** Legal name, industry, stage, founded year, headcount, where the team is based. One-sentence mission. Why it started. The point of view it stands for.

**3. The market.** The broad industry and the niche you work in. Trends right now. What is broken that you are betting against. Main players.

**4. What you sell.** For each line: name, what it does, who buys it, revenue baseline, status (active, new, sunsetting).

**Set 2, "Offer, customer, and brand"** (Cowork title `sb_setup_form_2`):

**5. The promise.** The one to three problems you solve. For each: aware or needs teaching. Value proposition in one sentence. The guarantee. Why customers pick you. A real result if you have one.

**6. The customer.** Buyer title and role. Their day and tools. The words they use. The outcome they want. What triggers the search. How long they take to decide. Three to five real examples.

**7. The brand voice and look.** Tagline and value prop in plain words. Voice descriptors. Phrases you use, phrases you avoid. Topics you cover, topics you avoid. Colors, fonts, logo notes.

**8. The positioning.** The enemy you are fighting. How you solve it differently. Brand personality in a few adjectives. The big concept. Three or four messages to own.

**Set 3, "How the company operates"** (Cowork title `sb_setup_form_3`):

**9. The team.** Departments and each lead. Team members who get their own profile: name, role, who they report to, full-time or contractor, location.

**10. This year's objectives.** One to three objectives. For each result: target number, owner, current status. The why. What you are saying no to.

**11. Active projects.** For each: name, owner, status, deadline, client-facing or internal, which department it sits under, key collaborators.

**12. Stack, workflows, and stakeholders.** Tools across the company. Where the truth lives for each workflow. Top repetitive workflows (when X, we do Y, it takes Z, output W, we want V). External stakeholders: investors, partners, vendors, top clients.

---

### Rules for Phase B

- Accept whatever the user gives. Do not pepper them with follow-ups.
- If the user types "skip all", stop the interview and build with defaults.
- If every answer comes back empty, build with the scaffolds only.

---

## Phase B build: personalize the vault

After the interview (or "skip all"), build everything you can. Work quietly, do not narrate each file.

### The one rule that matters

The Context scaffold files are **templates that show the section shape**. They are **not** the finished output. Do not leave a personal file full of `[brackets]`.

For each Context file you write:
1. Read the scaffold to learn the sections.
2. Replace every `[placeholder]` with real data from the interview and the corpus.
3. If a section has no data after you exhaust both, **delete that whole section**. Never leave a `[bracket]` in a finished personal file.
4. If only some bullets in a section have data, keep the section and drop the empty bullets.
5. Use the user's exact names, numbers, links, and phrases. Do not smooth their facts into vaguer wording.
6. A fact can belong in more than one file. Put it in each place it fits.
7. Set the frontmatter `updated:` to today's date.

A finished Context file should read like a real note about this person, not a blank form.

### What to build

**Context files** (create only the ones with real content):

- Solo: always write `Context/me.md`. Write `Context/business.md`, `Context/brand.md`, `Context/icp.md`, `Context/strategy.md` only where the interview or corpus has content.
- Business: always write `Context/operator.md`, `Context/organization.md`, `Context/team.md`, `Context/strategy.md`. Write `Context/brand.md` and `Context/icp.md` where there is content.

**Project folders.** From the projects category plus any briefs in the corpus. Match the structure to the detail: a bare mention gets a single `README.md`; a rich brief gets a `README.md` plus subfolders (`research/`, `drafts/`, `notes/`). Do not create empty subfolders. The `README.md` is always the index (overview, status, next steps).

**Business mode extras.** For each department named in the interview, create `Departments/{name}/README.md` with the lead and an empty `sops/` folder. For each named person, scaffold `Team/{person}/` with a profile note. If the interview named no people, leave `Team/` with just its `CLAUDE.md`.

**First daily note.** Create `Daily/YYYY-MM-DD.md` for today with a short session note (focus: vault setup, next steps based on the interview).

### Confirm and hand off

Tell the user, in a few lines:
- What was created (which Context files, how many projects, any departments or team profiles).
- Open this folder in Obsidian to see the vault (Open folder as vault).
- They can add more context anytime, just say so and you will update the right file.
- Suggest one next action based on what they shared.

---

## Guidelines

- Phase 0 is one question, the mode, via AskUserQuestion.
- Phase A is automated, no user input.
- Phase B is environment-aware. Detect `mcp__visualize__show_widget` first: available means Cowork (3 rich forms); not available means Claude Code or plain chat (plain-text brain dump). Same 12 categories either way.
- Always tell the user that dictation is the fastest way to answer.
- Do not use AskUserQuestion for the brain dump. It is for the mode choice only.
- Fetch every link, read every file, merge into one corpus before building.
- Scaffolds are templates, not outputs. Replace every `[placeholder]` with real data. If a section has no data, delete it. Never ship a personal file with `[brackets]` left in.
- Only create Context files that have real content.
- Create the first daily note and confirm at the end.
- Never use the em-dash character anywhere in the files you write.
