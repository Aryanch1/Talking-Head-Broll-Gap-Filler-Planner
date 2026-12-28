---
name: Talking Head Broll Gap Filler Planner
description: "Finds gaps in a talking head video where viewers will drift and plans honest B roll or on screen proof for each gap. Trigger with /talking-head-broll-gap-filler-planner, or in plain words such as use Talking Head Broll Gap Filler Planner for this. Help trigger: /talking-head-broll-gap-filler-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Talking Head Broll Gap Filler Planner

Author: Aryanmouli Cherupalli

Theme: AI Video and Short Form Production Systems

Finds gaps in a talking head video where viewers will drift and plans honest B roll or on screen proof for each gap.

## How to trigger this skill

**Command style**

- `/talking-head-broll-gap-filler-planner`
- `/talking-head-broll-gap-filler-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Talking Head Broll Gap Filler Planner for this"
- "Finds gaps in a talking head video where viewers will drift and plans honest B roll or on screen proof for each gap."
- "Run /talking-head-broll-gap-filler-planner on my details"

**Help style** - hear what this skill does without running it:

- `/talking-head-broll-gap-filler-planner help`
- "What does /talking-head-broll-gap-filler-planner do?"
- "What does this skill do?"
- "Explain the Talking Head Broll Gap Filler Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. transcript or script with timings
2. available footage or screenshots
3. claims made in the video

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Mark stretches over eight seconds with no visual change.
2. Match each gap to real footage, screenshot, or diagram.
3. Flag claims with no visual proof available.
4. Cut or shorten gaps that cannot be filled honestly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TALKING HEAD BROLL GAP FILLER PLANNER RESULT
Gap map: <...>
B roll matches: <...>
Unproven claims: <...>
Cuts: <...>
```

## Honesty rules

- Never use stock footage that implies results or events that did not happen.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sixty second script, three screenshots, one result claim.

Output:

```
TALKING HEAD BROLL GAP FILLER PLANNER RESULT
Gap map: Gaps at 0:12 to 0:24 and 0:38 to 0:50.
B roll matches: Screenshots cover first gap, diagram covers second.
Unproven claims: Result claim has no proof screenshot; soften wording.
Cuts: Trim the second gap by four seconds.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
