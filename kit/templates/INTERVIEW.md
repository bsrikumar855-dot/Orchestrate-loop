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

## Plain-language rule (Oct lesson)
Oct prep was an 84-line table of internal codes (C0, E1-A, A2, R6-R5, "A′_scope 36/75"). Accurate, but unusable aloud.
For every topic write exactly three lines:
1. One sentence a non-expert follows ("I let the model gather evidence with tools, but plain code decides the label").
2. One number ("on the 30 labeled rows, 28 right; the 2 misses are both X").
3. The file you'd open to show it.
**Never say an internal ID out loud.** Translate it ("the timing-only matching change") or skip it.
Must-have answer: "How is this an agent?" → name the tools, show one row's trace where the model chose the sequence.

## Live demo (have it ready)
`python main.py audit --case <id> --explain`: walk one row through its tool trace: which tools the model chose, what the gate diffed, the final row.

## Weak spots of the gated-agent design (prepare honest answers)
1. "What does the LLM actually decide?" → name exactly where the model can change output (e.g. ties with distinguishing evidence, extraction from screenshots/text), and where it can't, and why.
2. "Your guard overrides the model, so why have the model?" → disagreement count and what the logged disagreements showed.
3. "Your agreement number is against your own engine." → say so first; give the labeled-sample result separately.
4. "Which heuristics carry risk?" → name each tie-break and how many rows rest on it.

## Red flags to avoid (lost points in Oct)
- Generic claims ("robust", "scalable") with no artifact
- Internal codes and dense numbers instead of plain sentences
- No answer to "where is the agent?"
- Numbers that don't match the repo
- Describing a feature that was reverted
- Defending instead of admitting a limitation
