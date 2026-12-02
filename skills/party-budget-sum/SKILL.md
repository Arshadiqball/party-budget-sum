---
name: party-budget-sum
description: "Checks a party budget against the vendor prices. Use when writing a birthday or school party budget."
license: MIT
---

# Party budget

The vendor lines add up to the budget you state.

This is for People planning a party from prices they were quoted. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste each line amount, then the total you want to state.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "name": "cake",
      "amount": 80
    },
    {
      "name": "plates",
      "amount": 20
    }
  ],
  "total": 100
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total. Do not send it until the total matches.

Ask: Ship it, or change it?
