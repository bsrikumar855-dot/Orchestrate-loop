# INTERVIEW.md: 30-min AI judge prep (Oct: 19.5/30 → target 26+)

## Rubric (HackerRank published)
Technical depth & ownership 40% · Problem understanding & judgment 25% · Communication clarity 20% · Honesty & self-awareness 15%.
Ownership language: "I chose / I rejected / I reverted because <number>". Never "Claude built…".
Clarity: direct answer first → one concrete detail → link to the task → stop.

## Answer shape (every answer)
Failure mode → what we tried → the number that killed it → what shipped → where it still breaks.
Cite a file, test or decision ID in every answer. Never claim anything you can't point to.

## 60-second opener (fill after freeze)
- Problem in one line:
- Architecture in one line (model describes, code decides):
- The hardest call and how it was resolved (D-…):
- Evidence: N tests (re-derived at freeze: `pytest -q | tail -1`), sample accuracy …, noise floor …/30, cost $…/row
- Known limitation, stated first:

## Prepared answers (write from DECISIONS.md, rehearse aloud)
1. Why a deterministic core instead of letting the model decide?
2. Walk me through one row end to end.
3. What can the model influence, and what can it never influence? Prove it.
4. How do you know you didn't overfit the sample? (literal-grep test, change records, rejected ideas)
5. Where does your system fail? (FAILURE-MODES.md)
6. Every constant: where did it come from? (CONSTANTS.md tags)
7. What happens under prompt injection? (seam test name)
8. Why gpt-6.2-sol and this reasoning effort? Cost and noise numbers.
9. What did you try that didn't work?
10. What would you do with one more day?
11. How is the agent loop a real loop and not a decision tree?
12. How would this run in production at 100x volume?

## Red flags to avoid (lost points in Oct)
- Generic claims ("robust", "scalable") with no artifact
- Numbers that don't match the repo
- Describing a feature that was reverted
- Defending instead of admitting a limitation
