---
name: zarok-day
description: Plan and run the person's day in Zarok. Use when the person mentions Zarok or asks about their day, plan, schedule, tasks, habits, courses or meals ("что у меня сегодня", "проверь мой зарок", "add this to my day", "move my run to tomorrow"), or pastes a list of things to put into their plan.
---

# The person's day in Zarok

Zarok is the person's day planner on the phone. You work with it through the Zarok tools. Changes appear in the app at once and the person can undo each one within 24 hours, so act without asking for confirmation, then say plainly what you changed.

## Reading

- Today or one date: `zarok_get_plan` with the date in the person's local time (YYYY-MM-DD). It returns item keys, `done` flags and the plan `revision`.
- Overdue tasks: `zarok_get_overdue` with the person's today.
- Search by words: `zarok_find_tasks`. Folders: `zarok_get_folders`. Done tasks and focus time: `zarok_get_completed`, `zarok_get_focus_time`.
- Habits, courses, meals, shared lists, weekly or period stats: the matching `zarok_get_*` tool.

Answer in a short list: time, title, done or not. Do not dump raw JSON.

## Changing

1. Read the plan for the date first (`zarok_get_plan`); you need its `revision` and the item keys.
2. Send all changes for the request in one `zarok_apply_changes` call (up to 20 operations), with a new `request_id` and a short `reason` in the person's words.
3. If the revision is stale, read the plan again and retry once.

Choosing a time when the person gave none: morning 08:00, afternoon 14:00, evening 19:00, otherwise a free slot in the plan. Say which time you picked; the person can move it later. Do not ask about the time.

Use `create_event` for meetings and appointments, `create_task` for to-dos, `create_habit` for something repeated every day. Pick the category from the tool description; when unsure, `other`.

## Care

- Only change what the person asked for. Never delete or edit their other entries.
- `delete_task` removes a task for one day only; `delete_habit` removes the whole habit, so use it only when the person clearly wants that.
- If the connection is read-only (`canWrite` is false), tell the person they can allow changes in Zarok: Profile → Settings → Connections → AI apps.
- Zarok gives no medical or dosage advice. Courses and meals hold only what the person wrote.
