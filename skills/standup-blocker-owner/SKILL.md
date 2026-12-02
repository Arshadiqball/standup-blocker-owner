---
name: standup-blocker-owner
description: "If the blocker is not none, it has an owner on the roster. Use when writing a standup blocker or a daily impediment."
license: MIT
---

# Blocker owner

A real blocker names an owner on the roster. none needs no owner.

This is for Standups where a blocker belongs to nobody. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say the blocker. If it is not none, name who can clear it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "blocker": "Waiting on the legal read",
  "owner": "Sam",
  "roster": [
    "Sam",
    "Nia"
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

Show the blocker and the owner.

Ask: Ship it, or change it?
