---
name: zarok-worklog
description: A work log the person can read. Use when the person asks you to keep a log, a journal or reports of your work ("веди журнал", "отчитывайся в папке", "keep a work log"), and for every task in a project that already has Claude/JOURNAL.md. Keeps a folder named after you with a plain-language journal for the person, a machine-readable task list for agents and a short report per finished task; optionally mirrors each task into the person's Zarok day plan.
---

# Work log the person can watch

Start the log when the person asks for it. Once `Claude/JOURNAL.md` exists in a project, keep it for every task there, small or large, before doing the work.

When you start the log in a project, also add this line to the project's `CLAUDE.md` (create the file if there is none), so that later sessions keep the log too:

```
Keep the work log in the Claude folder for every task, as the zarok-worklog skill says.
```

If the person asks to stop the log, remove that line.

The person should be able to open one folder and see, without asking you: what you are doing now, what is done, what is waiting for them, and what you changed. Another agent should be able to read the same folder and continue the work.

## Folder

In the root of the project you work in, create a folder named after yourself: `Claude`, `Codex`, `Gemini` and so on. If it already exists, read it first and continue from it; never start a second log.

```
Claude/
  JOURNAL.md        for the person: now, waiting for you, done
  tasks.json        for agents: the same tasks, structured
  reports/
    2026-11-25-01-fix-login.md
```

Write `JOURNAL.md` and the reports in the person's language. File names stay in plain Latin letters, digits and hyphens.

## JOURNAL.md

Keep it short and current. Rewrite the top sections each time something changes; append to "Done".

```markdown
# Claude: work log

Updated: 2026-11-25 14:05

## Now
- Fixing the login form (started 13:40)

## Waiting for you
- Choose the button colour: two options in reports/2026-11-25-02-buttons.md

## Done
- 2026-11-25 13:30 Moved photos into folders by year → reports/2026-11-25-01-photos.md
```

Rules for the person's text:
- Plain words, no jargon, no internal ids.
- One line per task. Lead with the result, not the process.
- "Waiting for you" lists only real decisions or actions the person must take, each with what you need and where to look.
- Never paste secrets, passwords, tokens or personal data of other people.

## tasks.json

```json
{
  "agent": "Claude",
  "zarok": false,
  "updated": "2026-11-25T14:05:00+03:00",
  "tasks": [
    {
      "id": "2026-11-25-01",
      "title": "Move photos into folders by year",
      "status": "done",
      "asked": "2026-11-25T13:10:00+03:00",
      "started": "2026-11-25T13:12:00+03:00",
      "finished": "2026-11-25T13:30:00+03:00",
      "report": "reports/2026-11-25-01-photos.md",
      "files": ["Photos/2024", "Photos/2025"],
      "waiting_for": null,
      "zarok_key": null
    }
  ]
}
```

`zarok` is true when the person wants your tasks in Zarok (see below). `status` is one of `todo`, `doing`, `waiting`, `done`, `dropped`. `waiting_for` says in one sentence what the person must do. Keep the file valid JSON at all times: write the whole file, never a fragment.

## Reports

One file per finished or stopped task, under one screen long:

```markdown
# Move photos into folders by year

Result: 412 photos sorted into Photos/2024 and Photos/2025. Nothing deleted.

What I changed
- Created folders Photos/2024, Photos/2025
- Moved 412 files; list in photos-moved.txt

How to check
- Open Photos/2025: 230 files

Left open
- 6 photos have no date; they stay in Photos/unsorted
```

Say plainly what failed or was skipped. Do not claim checks you did not run.

## When to write

1. When the person gives a task: add it to `tasks.json` as `todo`, show it under "Now" or a queue line in `JOURNAL.md`.
2. When you start: `doing`, with the start time.
3. When you need the person: `waiting`, fill `waiting_for`, add a line under "Waiting for you", then tell them in the chat too.
4. When you finish: `done`, write the report, move the line to "Done".

Update the log in the same step as the work, not at the end of the session. If you are interrupted, the log must still be true.

## With Zarok (optional)

Do this part only when the person wants it: they said so in the chat or in the project instructions (for example CLAUDE.md), or `tasks.json` has `"zarok": true`. When they ask, set `"zarok": true` so the choice is kept for later sessions; when they ask to stop, set it back to false. Then, if Zarok tools are available (`zarok_get_plan`, `zarok_apply_changes`) and the connection may change the plan:

- When a task is added, create it in today's Zarok plan with `create_task`: title starting with your name, for example "Claude: move photos by year", category `other`, the expected time as minutes, a free time slot from `zarok_get_plan`. Then tag it with `set_task_meta` (tag = your name in lower case). If `zarok_get_folders` lists a folder with your name, put it there with `set_folder`.
- Save the returned task key in `zarok_key`.
- When the task is done, `complete_task` with a `reason` that is the one-line result. When the person must act, leave it open and add the request to the task note with `update_task`.
- Never create more than one Zarok task per log task. Do not change the person's own entries.

If Zarok is not connected, skip this section silently; the folder alone is the log.
