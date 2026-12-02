# kafka-topic-allow

People producing to a topic that exists.

Every topic is on the cluster list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/kafka-topic-allow
```

Manual:

```bash
cp -r skills/kafka-topic-allow ~/.claude/skills/kafka-topic-allow
```

## Command

```bash
python skills/kafka-topic-allow/scripts/check.py check skills/kafka-topic-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
