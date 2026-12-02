# DECISIONS.md: live decision log (the interview answers come from here)

| ID | Decision | Options rejected (why) | Evidence (spec line / numbers) | Consequence / limitation | Time |
|---|---|---|---|---|---|
| D-1 | Deterministic core; LLM returns an observation record only | LLM decides labels (unauditable, injection reaches outcome) | spec §… ; seam tests T-… | Model misperception near class boundaries can't be fixed by rules | |
| D-2 | Runtime model gpt-6.2-sol, effort medium; high only for flagged borderline rows | astra (cost per row ×…), low effort (noise floor …) | cost/row …; flips …/30 | | |

## Rejected ideas (with the number that killed each)
| Idea | Result | Why rejected |
|---|---|---|
