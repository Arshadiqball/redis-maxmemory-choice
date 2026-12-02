# redis-maxmemory-choice

People setting an eviction policy the capacity note chose.

The policy is one of the note's choices.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-maxmemory-choice
```

Manual:

```bash
cp -r skills/redis-maxmemory-choice ~/.claude/skills/redis-maxmemory-choice
```

## Command

```bash
python skills/redis-maxmemory-choice/scripts/check.py check skills/redis-maxmemory-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
