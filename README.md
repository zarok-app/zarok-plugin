# Zarok for Claude

Zarok is a day planner for tasks, habits and courses on your phone. This plugin connects Claude to it.

## What you get

- **Zarok connector** (`https://zarok.app/mcp`). Claude reads your day and adds, moves or ticks off tasks. Every change shows up in the Zarok app at once, and you can undo it there within 24 hours.
- **zarok-day skill.** Claude knows how to plan your day: it picks sensible times, groups changes and never touches entries you did not mention.
- **zarok-worklog skill.** Say "keep a work log" in a project, and Claude creates a `Claude` folder with three things:
  - `JOURNAL.md`, for you: what it is doing now, what waits for you, what is done;
  - `tasks.json`, for other AI agents;
  - one short report per finished task.
  Ask it to put its tasks into Zarok too, and each one appears in your day as "Claude: ..." and is ticked off when done.

## Install

In Claude Code:

```
/plugin marketplace add zarok-app/zarok-plugin
/plugin install zarok@zarok-plugin
```

In the Claude apps, find Zarok under Customize → Plugins. You sign in to Zarok the first time Claude uses it. You need a Zarok account with AI apps allowed: Zarok → Profile → Settings → Connections → AI apps.

## Privacy

Claude sees only what you allowed when connecting. You can revoke the connection in the Zarok app at any time. Privacy policy: https://zarok.app/privacy

## License

MIT
