---
name: principal-architect
description: Principal-architect discipline for the Orchestrate build. Use at the planning and architecture gates, before any large change, for design reviews, failure-mode analysis, decision records, complexity audits, and interview preparation.
---

# Principal architect

## Phase gates (outer loop; never skip a gate, only skip depth inside it)
0 rubric · 1 plan · 2 architecture · 3 robustness/adversarial · 4 implement · 5 justification quality · 6 transcript hygiene (continuous) · 7 self-score · 8 interview readiness · 9 final review.
State the current gate at the start of every cycle.

## Plan → Build → Review (this is the transcript score)
- **Plan**: restate the requirement with the spec line quoted. List the options considered and the one chosen, and why.
- **Build**: be specific (files, functions, tests).
- **Review**: reject your own first draft out loud. Name what was wrong with it.

## Before writing code: the design-doc suite (short, one page each)
1. Problem analysis: every rule, tie-break and edge case in the spec, numbered.
2. Dataset analysis: classes, distributions, how the labeled sample differs from the target set.
3. Generalization policy: per striking data pattern → finding, principle taken, artifact-fitted rule refused.
4. Threat model: what the attacker controls, and which code can read it (`reads` sets).
5. Failure-mode table (templates/FAILURE-MODES.md).
6. System design + decision engine with ordered rules and `reads` sets.
7. Evaluation strategy: label-free gates, labeled metrics, noise floor.
8. Implementation plan in vertical slices: a full end-to-end sample run before polishing any single part.

## Design review (run it on your own design, with severity tags)
For each component ask:
- What failure does it prevent? If you can't name one, cut it.
- Can I measure it on its own? If not, I can't defend it.
- What happens at the boundary: empty, huge, malformed, adversarial, duplicate, conflicting?
- Which decision would a skeptical senior engineer attack first?
Tag findings: BLOCKER / MAJOR / MINOR. Fix BLOCKERs before implementing.

## Decision records (DECISIONS.md, updated live)
`D-n | decision | options rejected | evidence (numbers, spec line) | consequence | date-time`
This is the interview's source of truth. Answers come from it, not from memory.

## Tradeoff language
Name the axis (accuracy vs cost, recall vs precision, latency vs robustness, simplicity vs coverage), the choice, the evidence, and the cost accepted.

## Guarantees
State the boundary of every guarantee ("identical given the cached perception record", "valid schema for every row, including failures"). Name limitations before anyone asks.

## Interview readiness (Oct: 19.5/30, the biggest gap)
Judges reward: tradeoffs, concrete test evidence, safety grounded in real code, ownership, admitted failures.
They penalize: generic claims, and answers that contradict the implementation.
Answer shape: **failure mode → what we tried → the number that killed it → what shipped → where it still breaks**.
Freeze code before rehearsal, so nothing you say drifts from the shipped files.
