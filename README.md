# brag-sheet-lock

Students listing activities a recommender is allowed to mention.

Every activity is in the log.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/brag-sheet-lock
```

Manual:

```bash
cp -r skills/brag-sheet-lock ~/.claude/skills/brag-sheet-lock
```

## Command

```bash
python skills/brag-sheet-lock/scripts/check.py check skills/brag-sheet-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
