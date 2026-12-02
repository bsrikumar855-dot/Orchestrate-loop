# Change records (one block per change, shipped or rejected)

## C-n: <short name>
- CHANGE: what was changed (files/functions)
- REQUIREMENT: exact spec line or domain principle (never "sample row X was wrong")
- CEILING: rows this gap could fix at most / rows wrong for unrelated reasons
- CLAIM: what should improve and why
- METRIC: field-level (e.g. label accuracy on col Y), not total score
- BASELINE: value + command that produced it
- RESULT: value + command that produced it
- BLAST RADIUS: rows changed total · right→wrong · wrong→right · wrong→wrong
- NOISE FLOOR: known flip rate (…/30). Is the change larger?
- COUNTERFACTUAL: feature disabled → the effect vanishes? (both arms on the same backend, verified)
- VERDICT: SHIP / REJECT, with one-line reason
