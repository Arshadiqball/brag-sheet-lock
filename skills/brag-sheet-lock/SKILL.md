---
name: brag-sheet-lock
description: "Checks a brag sheet against the activity log. Use when asking a teacher for a recommendation."
license: MIT
---

# Brag sheet

Every activity is in the log.

This is for Students listing activities a recommender is allowed to mention. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "math club",
    "tutoring",
    "soccer",
    "library desk"
  ],
  "picked": [
    "math club",
    "tutoring",
    "soccer"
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

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
