# Dual-agent playbook: Claude Code (Opus 5.5) + Codex (GPT-6.2), via ORCA

Goal: two different models catch each other's blind spots. One writer per file, one agent talking at a time (shared log.txt).
Default split: **Claude = builder + owner of the transcript. Codex = independent oracle, reviewer, adversary.**

## 1. Who does what, per phase
| Phase (hours) | Claude Code | Codex | Why two models |
|---|---|---|---|
| Spec (0-1) | Writes SPEC.md from problem_statement (Plan mode, effort high) | **Independently** writes SPEC-codex.md from the same statement, without seeing Claude's | Diff the two specs: every disagreement is an ambiguity to resolve before code |
| Plan (1-1.5) | Plan + architecture | Staff-engineer review of the plan (prompt 02) | Reviewer never saw the reasoning |
| Tests first (1.5-2.5) | n/a | **Writes failing contract and gate tests from SPEC.md only** (tests/oracle/), without seeing implementation | Tests from a different model don't share the builder's blind spots |
| Engine (2.5-5) | Builds the deterministic engine until oracle tests pass | Idle or hand-derives expected answers for 10 sample rows (see §3) | |
| Agent + gate (5-7) | Builds the tool loop, seen sets, diff gate, transport | Attack pass (prompt 07): injection, made-up IDs, budget, cache | |
| Iterate (7-end-25%) | Change records, one change at a time | Re-derives wrong rows independently; reviews each change's diff | Second opinion on every "fix" before it ships |
| Freeze (last 25%) | simplifier, spec-reviewer, docs from live numbers | `/review` against main: correctness only; docs-vs-code number check | Fresh eyes on the final zip |

## 2. Getting the most out of Claude Code
- **Effort ladder:** `medium` for routine work, `high` for engine and gate, `xhigh` for "why is this row wrong" in code you didn't write, `ultrathink` for one hard turn, `max` only for a stuck bug you're leaving it alone with. Don't leave `max` on.
- **Hardest problem fallback:** if a bug survives two `/clear` + better-prompt cycles at `xhigh`, try `/model fable` (Claude Fable 5.2, per the Claude Code docs) for that one problem, if your plan includes it.
- **Plan mode first** on every non-trivial change; "be ambitious" when you want edge cases + error states.
- **Give it a check:** Stop hook (tests must pass) is already in settings.json. For long unattended runs: `/goal all tests pass and validate.py is clean`.
- **Fan-out subagents** for wide reads ("use 4 subagents to map every reader of field X"); `spec-reviewer` / `adversary` are read-only and enforced.
- **Steer fast:** Esc on drift; after two failed corrections `/clear` + one better prompt; `/rewind` to try the bold option safely; "scrap this and implement the elegant solution" after a mediocre fix.
- **Evidence, not claims:** every report must show the command and its output.
- `/usage` mid-event; `/clear` between unrelated tasks; `/compact keep <focus>` on long sessions.

## 3. Getting the most out of Codex
- **Reasoning:** `high` for reviews, Extra High for the oracle re-derivation; GPT-6.2 Astra for multi-file review, Sol (bulk profile) for writing many tests.
- **Plan mode** (`/plan`) for its spec and test-writing passes.
- **Prompt shape:** goal + context (files/errors) + constraints + "done when".
- **Independent re-derivation (the oracle):** give Codex the dataset + SPEC.md, not the code. It hand-derives the expected output for 10 sample rows, including 3 the engine gets wrong. Disagreements = engine bug or spec ambiguity. (In BeforeCOOK the re-derivation ran late: 0 engine bugs, 3 errors by the re-deriving agent, 8 ambiguous-spec items. Run it early this time, when ambiguities are cheap to resolve.)
- `/review` against the base branch or uncommitted changes; `/fork` only when work truly branches; one chat per unit of work.
- Same mistake twice → ask Codex for a retrospective → add a rule to `.agents/skills/codex-review`.

## 4. Bake-off (one component only)
For the single hardest component (usually the class-boundary rule or the ownership/identity resolution): both agents implement it in separate ORCA worktrees from the same SPEC section in ≤60 min. Score both on the sample metric + seam tests; ship the better one, log the loser as a rejected idea with its number. Never bake-off more than one component; it doubles cost.

## 5. Handoff protocol (keeps log.txt clean and graded well)
1. Claude finishes its turn and commits.
2. You paste into Codex: "Pull; run pass <X> from codex-review; report in the skill format."
3. Codex finishes. You paste findings into Claude: "Independent review findings below. Reproduce each first; fix confirmed ones with change records; reject others with reasons."
4. Claude's turn shows: findings received, reproductions, accepted/rejected with reasons. That's the "iteration & verification" and "direction & ownership" slices of the transcript score.

## 6. Capacity and rate limits
24 hours of heavy use can hit plan rate limits. [Likely] Keep both agents warm: if one is limited, the other carries the current phase (Codex can build; Claude can review). Check `/usage` (Claude) and `/status` (Codex) at hour 6 and hour 12.

## 7. Codex credit prize
Past editions gave Codex credits to the top 3 who built with Codex. Make sure Codex's work is visible in the logged transcript (per the Dec rules on log.txt).
