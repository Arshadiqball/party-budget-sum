# party-budget-sum

People planning a party from prices they were quoted.

The vendor lines add up to the budget you state.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/party-budget-sum
```

Manual:

```bash
cp -r skills/party-budget-sum ~/.claude/skills/party-budget-sum
```

## Command

```bash
python skills/party-budget-sum/scripts/check.py check skills/party-budget-sum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
