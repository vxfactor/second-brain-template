# Daily Operator: Keep Your Brain Up to Date (Optional)

This is optional. Your second brain works fine without it. But a brain that never gets updated slowly goes stale, so this file gives you a simple once-a-day routine to keep it current.

Keep it basic. This is not a big machine. It is one short prompt you run once a day (or schedule to run for you) that catches your brain up on what happened and flags anything urgent.

## What the routine does

Once a day, you have Claude:

1. **Read what is new.** Your recent meeting notes, daily notes, and anything you jotted down since the last run.
2. **Write a short daily brief.** A quick summary into your `Daily/` folder: what happened, what is owed, what is next.
3. **Update any context that changed.** If a fact in your `Context/` folder is now out of date (a new client, a finished project, a changed priority), update that note.
4. **Flag anything urgent.** If something needs your attention today, it says so at the top, in plain words.

That is the whole job. No scoring, no dashboards, no extra tools. Just a daily catch-up.

## The copy-paste prompt

Copy this and paste it to Claude once a day. It works in Claude Cowork or Claude Code. Run it from inside your vault folder so the file paths resolve.

```
You are my daily operator. Run one pass over my second brain and stop when done.

1. Read the most recent notes in Daily/ and any new meeting notes I have added
   since your last run. Read CLAUDE.md and the Context/ folder so you have my
   current setup in mind.

2. Write today's daily brief to Daily/YYYY-MM-DD.md (use today's date). Keep it
   short and skimmable:
   - What happened / what is new
   - What is owed (replies, follow-ups, anything waiting on me)
   - What is next (the one or two things worth doing today)

3. If anything I told you today changes a fact in a Context/ note (a new client,
   a finished project, a changed priority, a new tool), update that note. Only
   change what actually changed. Do not rewrite notes that are still accurate.

4. At the very top of the brief, flag anything urgent in plain words. If nothing
   is urgent, say so.

Do not ask me questions. Read, write the brief, update what changed, and give me
a two-line summary of what you did.
```

Why the prompt says "do not ask me questions": a daily routine should just run. If you want to discuss something, do that in a normal chat. This prompt is meant to be fast and hands-off.

## How to schedule it (so you do not have to remember)

You can run the prompt by hand every morning, or you can have it run for you. Two ways, depending on which app you use:

- **Claude Cowork (scheduled task).** In the app, set up a scheduled task that runs the prompt above once a day. The catch: Cowork tasks run while the app is open, so this works if you keep the app running. Good enough for most people.

- **Claude Code (cloud routine or cron).** If you want it fully hands-off, use a Claude Code cloud routine (a scheduled agent) or a plain cron job on your machine. Point it at your vault folder and give it the same prompt. This runs on a timer whether or not any app is open.

Why two options: Cowork is simpler to set up but needs the app open. Claude Code is more hands-off but takes a bit more setup. Pick whichever matches how you already work. If in doubt, start by running the prompt by hand for a week, then automate it once you know it is useful.

## Keep it basic

That is the entire routine. Read, brief, update, flag. If you ever want more (deeper reviews, trend tracking, and so on) you can add it later, but you do not need any of that to keep a healthy second brain. A short daily catch-up is enough.
