---
name: second-brain-setup
description: Set up and personalize a second-brain vault in Claude Code. Verifies the vault folder structure, then runs a plain-text interview across 12 categories and fills the Context scaffolds with the user's real answers. Two modes, Solo (default) and Business. Use when the user runs /second-brain-setup or asks to set up, bootstrap, initialize, or onboard their second brain.
---

# Second Brain Setup (Claude Code)

Run this after the vault-template files have been copied into the current folder (the install step does that, see the flavor README). This skill does two things:

- **Phase A**: Verify the folder structure exists and create any missing folders.
- **Phase B**: Run a plain-text interview across 12 categories and fill the Context scaffolds with the user's real answers.

There is no visual form widget in Claude Code, so the whole interview is delivered as plain text. See Phase B for how.

## Pre-flight check

Look for `CLAUDE.md` in the current working directory only (do not search parent or child folders).

- **If `CLAUDE.md` is missing**: the vault-template was not copied in. Stop and tell the user to copy the contents of `vault-template/` into this folder first (point them at the flavor README), then re-run.
- **If `CLAUDE.md` exists**: the vault is in place. Check whether `Context/me.md` (or `Context/operator.md` for business) still contains bracketed placeholders like `[your name]`.
  - Placeholders still present, so this is a first run. Proceed with Phase A then Phase B.
  - No placeholders, so the vault is already personalized. Ask the user: re-run the interview and update files, or cancel. Do not wipe anything without a clear yes.

## Detect the mode

The mode is written in the `CLAUDE.md` frontmatter as `os-mode: professional` (Solo) or `os-mode: business` (Business). Read it and use it for the rest of the run.

Why: the install step already picked the mode (Solo keeps `CLAUDE.md` as-is, Business renames `CLAUDE.business.md` to `CLAUDE.md`). This skill follows that choice, it does not ask again. If the frontmatter is missing or unclear, default to Solo (`professional`) and mention it.

---

## Phase A: Verify structure

The vault-template already carries every folder and CLAUDE.md routing file, so this skill does not keep its own copies. Phase A only confirms the structure is present and fills any gaps.

### Step A.1: Check the folders exist

Run a quick check for the shared base folders:

```bash
for d in Context Projects Daily Resources Skills Intelligence; do
  [ -d "$d" ] || echo "MISSING: $d"
done
```

Recreate any that print as MISSING:

```bash
mkdir -p Context Projects Daily Resources Skills
mkdir -p Intelligence/meetings Intelligence/competitors Intelligence/market Intelligence/decisions Intelligence/archive
```

**Business mode** also expects these. Create any that are missing:

```bash
mkdir -p Intelligence/processes Departments Team Onboarding Resources/templates
```

Why: the copy step should have brought all of this over. This check just catches a partial copy so the interview has somewhere to write.

### Step A.2: Confirm the routing files are present

Each major folder should already hold its own `CLAUDE.md` (the per-folder routing index) plus the root `CLAUDE.md`. Do not rewrite them. If any are missing, tell the user the copy step was incomplete and to re-copy `vault-template/` rather than hand-authoring them here.

### Step A.3: Confirm and move on

Tell the user, in one or two lines:
- Structure verified in **[mode]** mode.
- Recommend opening this same folder in Obsidian later (Open folder as vault) to browse the notes.
- "Now let's personalize it. This is the part that makes the vault yours."

Then go to Phase B.

---

## Phase B: The interview (plain text)

This is a guided brain dump across **12 categories** of the user's life and business. In Claude Code there is no form widget, so you deliver it as plain text and read plain-text answers back.

The bullets under each category are **inspiration prompts**. The user riffs on whatever lands. They do not have to answer every bullet. A blank category is a skip.

The pitch to the user: sit down for an hour, pour a coffee, and brain-dump. It is not only so the assistant feels personal on day one, it is a useful exercise in itself.

### Step B.1: Pick the input mode

Use `AskUserQuestion` for this one choice only (not for the interview content). Question: `How do you want to give me your context?`

- `One big paste` so the user pastes all 12 categories in a single message. Best when they already have notes or want to move fast.
- `Category by category` so you post each category and wait for their answer before the next. Best for a slower, guided pass.
- `Skip to defaults` so you skip the interview and build from the scaffolds as-is.

Recommend **voice dictation** either way: open phone or Mac dictation (or Whisper), ramble for two to five minutes per topic, and paste the transcript. Talking is faster and more honest than typing. Why: the goal is real specifics in the user's own words, and most people say more than they type.

The user can also paste links (a LinkedIn profile, an About page, a Notion page, a Google Doc) or local file paths (a brand guide PDF, an OKR doc). You will fetch and read those in Step B.3.

### Step B.2: Post the 12 categories

Use the category set that matches the mode (Solo set or Business set below).

- **One big paste mode**: post all 12 categories as a numbered list in one message, with the bullets as inspiration, and ask the user to paste everything in one reply. Tell them to leave a category out to skip it.
- **Category by category mode**: post one category at a time. After each answer, immediately post the next. Do not ask follow-up questions. Do not summarize between categories. Accept whatever they give.

Tell the user they can type "skip all" at any point to jump to the build with whatever you have so far.

**Accept any format**: typed notes, a dictation transcript, pasted docs, links, or file paths. Take what you can from each.

### Step B.3: Ingest as answers arrive

For each category answer:

1. **Typed text or transcript**: keep it raw, tagged by category. Do not paraphrase the facts.
2. **Links** (one per line): for each `http(s)` URL, fetch it and pull the relevant content. For a search-style URL, search instead.
3. **Local file paths**: read the file.
   - `.md`, `.txt`, `.json`, `.yaml`, `.csv`: read directly.
   - `.pdf`: read it (use a page range if it is long).
   - `.docx`, `.pptx`, `.xlsx`: try `pandoc` or `textutil` via Bash if available, otherwise ask the user to export to PDF or markdown and re-share.
   - Images or screenshots: read them (they can be looked at directly).
4. **Folder paths**: list the folder, then read each file inside.

Merge everything into one working corpus, tagged by category. Keep the user's exact names, numbers, URLs, and phrases.

### Step B.4: One last context sweep

Before you build, ask once (plain text, or `AskUserQuestion` with a single question): "Anything else I should pull from before I build? Paste links (LinkedIn, website, Notion, Google Docs), point me at a local file or folder, or paste raw text. The more I have, the less generic your vault is on day one."

If they share more, ingest it the same way as Step B.3. If they say no or skip, build with what you have.

---

## The 12 categories

### Solo mode (os-mode: professional)

**1. You.**
- Name, role or title, location, industry
- When and how you do your best work (mornings, deep blocks, after a walk)
- If a respected peer introduced you in a room, how would you want it phrased
- Five words or phrases that describe you

**2. Your origin and point of view.**
- Why you started or joined what you do now
- A belief you hold even when it is unpopular
- The big idea your work is built on
- What or who you are working against (a category, a habit, a status quo)

**3. What you sell.** (one paragraph per revenue line, or skip if none yet)
- Name, what it does, who it is for, stage
- Current revenue baseline if you have one
- How it came to exist, what made you start it

**4. The promise.**
- The one to three problems you solve for customers
- For each: are customers already aware of it, or do you have to teach them
- Your value proposition in one sentence
- The promise or guarantee you make, spoken or unspoken
- Why customers actually pick you, in their words if you have heard them

**5. The customer.**
- Title, role, industry, responsibilities
- What their day looks like, what tools they live in
- The words they use to describe their problem
- The outcome they want
- The situation they are in before they come to you, what triggered the search
- How long they usually take to decide
- The media, podcasts, or creators they follow
- Three to five real examples (names, LinkedIn profiles, or companies)

**6. Your voice and look.**
- Tone words that fit (direct, warm, dry, technical, playful, serious)
- Five words that describe how you sound
- Signature phrases you actually use
- Words or phrases you would never use
- Topics you love talking about, and topics you keep private
- Brand colors, fonts, taglines if you have them
- The feeling people should carry away after reading your stuff
- Or paste a writing sample or link and let the assistant pull the voice from it

**7. Your positioning.**
- The thing you are fighting (a category, a habit, a competitor type)
- How you solve the problem differently from the obvious alternatives
- Three or four messages you want tied to your name

**8. This year's priorities.**
- One to three outcomes with a number attached (revenue, audience, ship date)
- The why behind each
- What you are saying no to in order to focus here

**9. Active projects.** (for each)
- Name, one-line purpose, status, deadline if any
- Who else is involved

**10. The people you work with.**
- Team, contractors, key external contacts
- For each: name, role, how you work together
- Skip if you are fully solo

**11. Your stack.**
- Tools across communication, meetings, CRM, content, finance, dev, automation
- Where the source of truth lives for each main workflow (where deals live, where decisions live, where writing happens, where the calendar lives)

**12. Drains and workflows to automate.**
- The top one or two painful, repetitive workflows. Use: when X happens, I do Y, it takes Z time, the output is W, what I want is V
- What is draining your attention right now (unclosed loops, decisions sitting unmade, things overdue)

### Business mode (os-mode: business)

**1. You, as operator.**
- Name, title, department, who you report to
- What you can sign off on alone
- Location, working style
- What is draining your attention right now (unclosed loops, decisions unmade)

**2. The company.**
- Legal entity name, industry, stage
- Founded year, headcount (full-time plus contractors)
- Headquarters and where the team is based
- One-sentence mission
- Why the company started
- The belief or point of view the company stands for

**3. The market.**
- The broad target industry
- The specific niche you operate in
- Trends and hot topics right now
- What is broken in the industry, the thing you are betting against
- What changed in the last five to ten years
- The main players (incumbents, competitors, adjacent categories)

**4. What you sell.** (for each revenue line)
- Name, what it does, who buys it
- Current revenue baseline, status (active, new, sunsetting)

**5. The promise.**
- The one to three problems you solve for customers
- For each: are customers aware of it, or do you teach them
- Value proposition in one sentence
- The promise or guarantee you make
- Key features and capabilities that deliver the value
- Why customers pick you over alternatives
- The kind of results you deliver, with a real example if you have one

**6. The customer.**
- Who is in charge of buying (title, role, responsibilities)
- What their day looks like, what tools they use
- The words they use to describe their problem
- The outcome they want
- The situation before buying, what triggered them to look
- How long the buying decision takes
- Market trends affecting them right now
- Media, podcasts, or creators they follow
- Three to five real examples (LinkedIn profiles or companies)

**7. The brand voice and look.**
- Tagline and value prop in plain language
- Voice in a paragraph or as descriptors (direct, warm, dry, technical)
- Five words that describe how the brand sounds
- Signature phrases used across your content
- Words or phrases you would never use
- Topics you love covering, and topics you avoid publicly
- Brand colors, fonts, logo notes
- The feeling readers and customers should carry away

**8. The positioning.**
- The thing you are fighting (a category, a status quo, a competitor type)
- How you solve the problem differently from obvious competitors
- Brand personality in five adjectives
- The big concept the company is built on
- Three or four messages you want tied to the brand

**9. The team.**
- The departments and the lead for each
- Team members who get their own profile folder. For each: name, role, reports-to, full-time or contractor, location

**10. This year's OKRs.**
- One to three objectives for the year or quarter
- For each key result: target number, owner, current status
- The why behind each objective
- What you are saying no to in order to focus here

**11. Active projects.** (for each)
- Name, owner, status, deadline if any
- Client-facing or internal
- Which business unit or department it sits under
- Key collaborators

**12. Stack, workflows, and stakeholders.**
- Tools across communication, meetings, CRM, project management, content, finance, dev
- Where the source of truth lives for each main workflow
- The top three painful, repetitive workflows. Use: when X happens, we do Y, it takes Z, the output is W, what we want is V
- External stakeholders (investors, partners, vendors, top clients): name, type, nature of the relationship

---

## Phase B build: fill the vault

After the interview (or "skip all"), build everything you can from what the user gave you. Work quietly, do not narrate each file.

### The Context scaffolds are fill-in files, not outputs

The `Context/*.md` files carry `[bracketed placeholder]` hints on purpose, so a user can fill them by hand later. When you have real answers, replace the placeholders with the user's real data. For every file you touch:

1. **Read the existing scaffold** to learn its section order and frontmatter shape.
2. **Replace every `[bracketed placeholder]`** with real data from the interview plus the corpus. Delete the "fill in the brackets" prompt lines once answered.
3. **If a section has no supporting data** after checking both the answers and the corpus, remove that whole section rather than leaving brackets behind. The finished file should carry no stray `[brackets]`.
4. **If only some bullets have data**, keep the section and drop the empty bullets.
5. **Use the user's exact words, names, numbers, URLs, and quotes.** Do not paraphrase facts, keep the specifics.
6. **A single fact can belong in more than one file** (for example, who you sell to belongs in both `icp.md` and the positioning in `brand.md`). Put it in each file where it fits.
7. Set frontmatter `updated:` to today's date.

A finished Context file should read like a real note a teammate wrote, not a blank form. If it still reads like a form, go back and fill it.

**No em dashes anywhere.** Use a period, comma, colon, parentheses, or the word "to" instead. This holds in every file you write.

### Which files to fill

Fill a file only when there is real content for it. Do not create empty files.

**Solo mode** maps the 12 answers like this:
- `Context/me.md` (always): from 1 (identity, working style, peer intro, attributes), 2 (origin, POV, big idea, enemy), 12 (drains, unclosed loops), plus corpus.
- `Context/business.md`: if 3 had content. Revenue lines, stage, baseline, origin.
- `Context/services.md`: if 3 lists more than one line, or the corpus has product docs.
- `Context/pain-points.md`: if 4 named problems or 2 surfaced one. Note whether customers are aware or need teaching.
- `Context/icp.md`: if 5 had content. Role, day, language, outcome, trigger, decision time, media, examples.
- `Context/brand.md`: if 6, 7, or 4 had content. Value prop and why-pick-you from 4; voice, phrases, words-to-avoid, feeling, colors from 6; enemy, differentiation, messages from 7.
- `Context/strategy.md`: if 8 had content. Priorities, the why, explicit nos.
- `Context/team.md`: if 10 had content.
- `Context/infrastructure.md`: if 11 or 12 had content. Tool stack plus workflows to automate.

**Business mode** maps the 12 answers like this:
- `Context/operator.md` (always): from 1.
- `Context/organization.md` (always): from 2.
- `Context/market.md`: if 3 had content.
- `Context/services.md`: if 4 had content.
- `Context/pain-points.md`: if 5 surfaced problems.
- `Context/icp.md`: if 6 had content.
- `Context/brand.md`: if 7 or 8 had content.
- `Context/team.md` (always): from 9.
- `Context/strategy.md` (always): from 10.
- `Context/infrastructure.md`: if 12 listed tools or workflows.
- `Context/stakeholders.md`: if 12 named external stakeholders.

### Build the project folders

Solo from answer 9, Business from answer 11, plus any project briefs in the corpus. Match the structure to the detail:
- A simple mention: just a `README.md`.
- Moderate detail (scope, deadlines, people): `README.md` plus a relevant subfolder.
- Rich detail (briefs, research, several workstreams): `README.md` plus `research/`, `specs/`, `drafts/`, or `notes/` as the content calls for.

The `README.md` is always the index: overview, current status, key resources, next steps, with frontmatter `type: project`, `status: active`, and today's dates. Do not cram everything into the README, route content into the right subfile. Do not create empty subfolders.

**Business mode** also: create `Departments/{name}/README.md` for each department from answer 9 with the lead's name and a `sops/` subfolder. For each named person in answer 9, scaffold a profile folder under `Team/` with the person's name, role, and reports-to. If no people were named, leave `Team/` with just its routing file.

### First daily note

Create `Daily/YYYY-MM-DD.md` (today):

```markdown
---
type: daily-note
date: YYYY-MM-DD
---
# YYYY-MM-DD

## Session
- Focus: Initial vault setup and onboarding
- Completed: Verified structure, ran the interview, filled context
- Next steps: [based on what the user told you]
```

### Confirm

Tell the user, briefly:
- What got filled (which context files, how many projects, any departments or team profiles).
- "Open this folder in Obsidian (Open folder as vault) to browse it."
- "Add more anytime, just tell me and I will update the right file."
- One suggested next action based on what they shared.

## Guidelines

- The mode is already set by the install step. Read it from frontmatter, do not ask again.
- Phase A only verifies and gap-fills folders. It carries no reference copies of its own.
- The interview is plain text. Use `AskUserQuestion` only for the input-mode choice, never for the answers.
- Recommend voice dictation. Accept typed notes, transcripts, links, docs, file paths, or skips.
- Fetch every link, read every file and folder, merge into one corpus before building.
- Context scaffolds are fill-in files. Replace the `[brackets]` with real data. If a section has no data, drop it, never leave brackets in a filled file.
- Keep the user's exact names, numbers, URLs, and phrasing.
- No em dashes in anything you write.
- Do not narrate each file. Build quietly, summarize at the end.
