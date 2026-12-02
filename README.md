# standup-blocker-owner

Standups where a blocker belongs to nobody.

A real blocker names an owner on the roster. none needs no owner.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/standup-blocker-owner
```

Manual:

```bash
cp -r skills/standup-blocker-owner ~/.claude/skills/standup-blocker-owner
```

## Command

```bash
python skills/standup-blocker-owner/scripts/check.py check skills/standup-blocker-owner/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
