# CONSTANTS.md

Provenance tags: **SPEC** (quoted from the problem statement) · **STANDARD** (domain/industry standard, cited) · **MEASURED** (fitted on samples; method stated) · **BOUND** (safety cap/floor) · **JUDGEMENT** (chosen, untuned. Say so; never claim "chosen after evaluation").

| Name | Value | Tag | Source / method | Where used |
|---|---|---|---|---|
| MAX_AGENT_STEPS | 8 | BOUND | caps cost and loops | agent/loop.py |
| MODEL | gpt-6.2-sol | JUDGEMENT | cost vs accuracy, see D-2 | agent/client.py |
| BUDGET_USD | 90 | BOUND | $100 credits minus margin | agent/cost.py |
