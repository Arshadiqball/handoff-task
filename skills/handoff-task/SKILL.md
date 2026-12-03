---
name: handoff-task
description: "Every handoff task has an owner on the roster and a date on or after today. Use when writing a handoff, a coverage note, or a transfer list."
license: MIT
---

# Handoff task

Every task has an owner on the roster and a date on or after today.

This is for People handing work to someone who is actually on the team. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the tasks and who accepted them.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Watch the Friday invoice job",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show owner, task, and date.

Ask: Ship it, or change it?
