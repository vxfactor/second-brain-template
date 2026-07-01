# Design Decisions: Why This Second Brain Works the Way It Does

This is the "why" document. If you want to know how to use the template, read the top README first. This file explains the reasons behind each choice, so you understand what you are working with and can change it with confidence.

Plain rule for reading this: every section names a decision and then gives a short "Why:" note. If you only read the Why notes, you still get the point.

---

## 1. What a "second brain" is, and why it makes an AI assistant so much better

A second brain is just a folder of plain notes that hold everything an AI assistant needs to know about you and your work: who you are, what you sell, who your customers are, how you write, what you are working on, and what happened recently.

Without it, every new chat starts cold. You re-explain your business, your tone, and your goals from scratch, every single time. The assistant is smart but has amnesia.

With it, the assistant reads your notes at the start and already knows the context. You skip the re-explaining and go straight to the work. The same request ("write me a post", "draft this email", "what should I focus on today") produces a far better answer because the assistant is grounded in your real situation instead of guessing.

Why: The single biggest thing that makes an AI assistant useful is persistent context. A model that remembers your world gives sharper, more personal answers than one that meets you fresh each time. The second brain is that memory, stored as files you control.

---

## 2. Why plain markdown files in folders, not a database or an app

Everything here is plain text (markdown) organized into folders. There is no database, no special app, no login, no server.

Why:

- **Portable.** Text files open anywhere, on any computer, forever. You can email them, back them up, or move them to a new machine with a simple copy.
- **Future-proof.** Markdown has been readable for decades and will stay readable. An app can shut down or change its format. A plain folder cannot.
- **You own it.** The notes live on your disk. No company holds them hostage, no subscription gates access, nothing gets deleted when a service closes.
- **Any AI can read it.** Because it is just text, any assistant (today's or next year's) can read the whole thing with no import step. You are not locked to one tool.
- **Obsidian is only a nice layer on top.** Obsidian (the free note app) gives you a pretty editor, a search box, and a visual map of how notes connect. But it reads the exact same folder of markdown files. If you stopped using Obsidian tomorrow, your notes would be completely intact. The folder is the real thing; the app is optional polish.

The lesson: keep the data simple and open, and let the tools sit on top of it. Simple text outlasts every app.

---

## 3. Why there is a CLAUDE.md file, and why it loads first every session

At the root of the vault sits a file called `CLAUDE.md`. The AI assistant reads it first, before anything else, at the start of a session.

Think of `CLAUDE.md` as two things in one: a **map** and a **rulebook**.

- As a map, it says where things live: "context about you is in Context/, active work is in Projects/, what happened lately is in Daily/", and so on.
- As a rulebook, it says how to behave: where to save new notes, how to name them, what tone to use, what never to touch.

Why: Without this file, the assistant does not know where to put anything or where to find anything. It would guess, and guesses drift. A dumped note lands in the wrong place, a fact gets missed because the assistant did not know to look. `CLAUDE.md` is the one file that makes the whole folder legible to the AI. It is read first because a map is only useful before you start walking, not after you are lost.

Keep it lean. `CLAUDE.md` loads every single session, so it should be routing and rules only, not long explanations. The long explanations belong here, in docs/. A bloated `CLAUDE.md` wastes the assistant's attention on essays when all it needed was directions.

---

## 4. Why every major folder gets its OWN CLAUDE.md routing index

It is not just the root. Each major folder (Context, Projects, Daily, and the rest) has its own small `CLAUDE.md` that describes what belongs in that folder and how it is organized.

Why: This is called progressive disclosure. Instead of loading one giant file that describes the entire vault, or scanning every file to figure out where something goes, the assistant reads the small local map for the folder it is working in. When it opens Projects/, it reads Projects/CLAUDE.md and learns the local rules for projects, nothing more. This keeps each read small, focused, and fast, and it means the vault can grow to thousands of files without the assistant ever having to hold the whole thing in its head at once.

This mirrors a well-established practice: putting a local instruction file in each folder so an AI reads the right small context at the right moment, rather than one enormous global file. Small local maps beat one huge map.

---

## 5. Why these specific folders

The vault uses a small set of top-level folders. Each has one clear job.

- **Context/** is who you are and what your business is. Your identity, your offer, your customers, your voice, your positioning, your goals. This is the material the assistant needs to sound like you and understand your world. It is filled in during onboarding and rarely changes day to day.
- **Projects/** is your active work. One folder per project, each with a README that says what the project is, where it stands, and what happens next. This is where in-flight work lives.
- **Daily/** is what happened, day by day. One note per day. This is how the assistant remembers across sessions (see section 6).
- **Intelligence/** is what you learn about the outside world: meeting notes, competitor notes, market notes, and decisions you have made. It is the record of signals and choices, kept separate from your own identity (Context) and your active work (Projects).
- **Resources/** is your reusable stuff: prompts, frameworks, swipe files, templates. Things you reach for again and again but that are not tied to one project.
- **Skills/** is where custom instructions for specific tasks live (for example, "how to write a LinkedIn post in my voice"). Each skill carries its own notes and examples so the assistant does the task your way.

Why the split: Each folder answers a different question. Context answers "who are you", Projects answers "what are you working on", Daily answers "what happened", Intelligence answers "what did you learn or decide", Resources answers "what do you reuse", Skills answers "how do you do specific tasks". Keeping those questions in separate folders means the assistant always knows where to look and where to save. Mixed folders create confusion; single-purpose folders stay clear.

For the business/team version, three extra folders appear:

- **Departments/** for how the company is organized by function, each with its own charter and standard operating procedures.
- **Team/** for a profile per person: their role, who they report to, their own daily notes and tasks.
- **Onboarding/** for the documents a new hire needs to get up to speed.

Why the business extras: A solo operator is one person; a company is many people, functions, and processes. Those three folders give the vault a place to hold that structure. A solo vault does not create them, because a solo operator does not need them. The structure matches the shape of the work.

---

## 6. Why "daily notes as state": the Daily/ folder is the memory across sessions

The Daily/ folder holds one note per day. Each note records what you focused on, what got done, and what comes next.

Why: An AI assistant does not automatically remember what happened in yesterday's chat. Each session is a fresh start. The daily note is how you carry state forward. At the start of a session the assistant can read the most recent daily notes and pick up where things left off, instead of asking you to recap. At the end of a session it writes a short entry, so tomorrow's session inherits today's progress.

This is the difference between an assistant that forgets every night and one that keeps a running thread. The daily note is a simple, dated log, but it is doing the heavy lifting of continuity. Write the note, and the assistant remembers; skip it, and it forgets.

---

## 7. Why wikilinks and consistent frontmatter

Two small conventions hold the vault together: wikilinks and frontmatter.

- **Wikilinks** are the `[[double bracket]]` links between notes. Write `[[Acme Corp]]` in a meeting note and it connects to the Acme Corp note. Do this consistently and your notes form a web: a person connects to the meetings they were in, a project connects to the customer it serves, a decision connects to the notes that led to it.
- **Frontmatter** is the small block of labels at the top of each note (things like type, status, date, owner). It is written in a plain key-and-value shape between two `---` lines.

Why wikilinks: Connected notes are far more useful than isolated ones. When notes link to each other, the assistant can follow the trail (from a project to its customer to the last meeting with them) and Obsidian can draw a visual graph of how everything relates. That graph is not decoration; it is a live map of your knowledge that grows as you link.

Why consistent frontmatter: The labels make notes queryable. When every project note carries `status: active`, you (or the assistant) can ask "show me every active project" and get a clean answer. Obsidian's built-in database views rely on these labels. Consistency is the whole point: if half your notes say `status` and half say `state`, no query can find them all. Pick the labels once, use them everywhere.

---

## 8. Why start SIMPLE and let it grow

On day one the vault is small: roughly thirty to forty files. That is deliberate. Over time it grows to hundreds, then thousands, of notes.

Why: The temptation is to design an elaborate structure up front, with deep folders and rules for every imaginable case. That is a mistake. You do not yet know which parts you will actually use, and an over-built structure is heavy to maintain and easy to abandon. A small, clear structure that you actually fill in beats a perfect structure that sits empty.

So the template gives you the few folders that matter and lets the content accumulate naturally. When a folder gets crowded, you add a subfolder then, driven by real need, not by guesswork on day one. Grow the structure to fit the notes, not the other way around. Simple and used will always beat complex and ignored.

---

## 9. Cowork versus Claude Code: the honest difference

There are two ways to use an AI assistant with this vault, and they suit different people.

- **Claude Cowork** runs in the Claude Desktop app (macOS, Windows, and Linux in beta). It is a paid feature (Pro, Max, Team, or Enterprise), and it is not on the web or on mobile. You switch to it with the mode selector (Chat / Cowork) inside Claude Desktop. It has a normal chat window, buttons, and forms. You point it at your vault folder and talk to it. No terminal, no commands to memorize. It is the friendly front door.
- **Claude Code** runs in more places: the terminal, the VS Code extension, JetBrains IDEs, a desktop app, and the web at claude.ai/code. It is more scriptable and suits people who want tighter control or scheduled runs that fire on their own.

Both install the same `second-brain` plugin from this GitHub repo used as a plugin marketplace, and both read and write the exact same vault of markdown files. The vault does not care which one you use.

Honest guidance on picking:

- If you just want to get going without fuss, use **Cowork**. It is the right choice for most people and there is no shame in it; the vault works fully.
- If you want to automate things, run scheduled updates, or like fine-grained control, use **Claude Code**.

Why name the difference plainly: People waste time worrying they picked the "wrong" tool. There is no wrong tool here. Same plugin, same vault, same files, your choice. Start with whichever feels comfortable and switch anytime, because your notes never move.

---

## 10. What we deliberately left out of this "basics" version, and why

This template is the basics done well. Several more advanced pieces exist in fuller setups, and we left them out on purpose. Here is what and why.

- **A trust-tier source system.** In a bigger setup you can tag every source by how much you trust it (official docs versus a random blog) so the assistant weighs them differently. Left out because it adds rules and upkeep that a first-time user does not need. Start by trusting your own notes; add source ranking later if you ever need it.
- **An automated optimizer or audit pass.** Advanced setups run a routine that scores the vault, spots stale or messy notes, and suggests fixes. Left out because it is a layer on top of a working vault, not a starting requirement. Keep your notes by hand first; automate the cleanup later.
- **An MCP server.** This is a plumbing piece that lets the assistant reach into outside tools and live data. Left out because it is setup and maintenance that most people do not need on day one, and it is easy to add when a real need appears. The vault is fully useful without it.
- **A dashboard.** A visual control panel that shows the state of everything at a glance. Left out because Obsidian already gives you search and the graph view, which cover the basics. A custom dashboard is a nice-to-have for later, not a starting point.

Why leave these out at all: Every extra system is another thing to learn and keep running. The fastest way to abandon a second brain is to make it too heavy before it has proven useful. So this version ships the parts that pay off immediately (folders, routing files, daily notes, links) and treats the rest as advanced add-ons you can bolt on once the basics are a habit. You can always add more. You can rarely take heavy structure back out.

---

*Maintained by Silver AI Consulting.*
