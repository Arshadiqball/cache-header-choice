# cache-header-choice

People choosing a cache header from the spec.

The value is one of the spec values.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cache-header-choice
```

Manual:

```bash
cp -r skills/cache-header-choice ~/.claude/skills/cache-header-choice
```

## Command

```bash
python skills/cache-header-choice/scripts/check.py check skills/cache-header-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
