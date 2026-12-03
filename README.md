# handoff-task

People handing work to someone who is actually on the team.

Every task has an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/handoff-task
```

Manual:

```bash
cp -r skills/handoff-task ~/.claude/skills/handoff-task
```

## Command

```bash
python skills/handoff-task/scripts/check.py check skills/handoff-task/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
