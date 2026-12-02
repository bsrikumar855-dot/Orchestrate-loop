# Prompt pack (paste in order). Fill [brackets] from the real problem_statement.md / AGENTS.md only.

---
## 01 · Kickoff (Claude Code, first message, Plan mode ON)
You already read AGENTS.md and are logging to log.txt per its rules. Keep doing that every turn, unprompted. This adds strategy; it does not replace AGENTS.md.
Load .claude/skills/orchestrate-core, principal-architect, claude-code-max and top-finishers, and apply them throughout.
Build until 5 PM IST [date]; then package and submit. Work Plan → Build → Review: state your plan and reasoning before building, be specific while building, say why you reject your own first draft, and name the phase gate each cycle.
Gate 0-1 now, no code yet:
1. Read problem_statement.md fully. Write SPEC.md: every requirement, rule, tie-break and edge case, numbered, each with its quoted source line.
2. Exact output contract from AGENTS.md [section]: columns, order, types, allowed values.
3. Dataset analysis of the samples: classes, distributions, how labeled samples may differ from the target set.
4. An 'Out of scope' list: what we will NOT build, and why.
5. Propose 2 architectures (workflow vs agent loop for the perception layer) with tradeoffs. Recommend one.
Runtime model: gpt-6.2-sol via the OpenAI Responses API, strict structured outputs, $90 hard budget.
Read OCT-AUDIT.md and WINNERS-AUDIT.md first. Default architecture: read-only tools → model loop → submit_* tool → deterministic gate (WINNERS-AUDIT pattern 1). the plan must fix all three Oct gaps (no agent loop, oversized code, interview clarity).
Stop after the plan. I'll have it reviewed before you build.

---
## 02 · Plan review (Codex in its ORCA worktree, Astra, high)
Use the codex-review skill. Read problem_statement.md, AGENTS.md, then SPEC.md and the plan below. Act as a staff engineer reviewing a design before any code exists.
Find: requirements SPEC.md missed or misquoted, contract errors, places the plan lets the model decide outcomes, components that don't prevent a named failure, and the 3 riskiest assumptions. Severity-tag each finding. No style comments.
[paste plan]

---
## 02b · Independent spec + oracle tests (Codex, before seeing Claude's work)
Use codex-review. From problem_statement.md and AGENTS.md only (do not open SPEC.md or code): 1) write SPEC-codex.md, every requirement and tie-break numbered with its quoted source line; 2) write failing tests in tests/oracle/ for the output contract and each tie-break; 3) hand-derive expected output for 10 sample rows in ORACLE.md with the reasoning per row. Report what you found ambiguous.
→ Claude: "Diff SPEC.md against SPEC-codex.md. Resolve every disagreement with the quoted line; log decisions. Oracle tests must pass before the engine is done."

---
## 03 · Architecture + design docs (Claude Code)
Reviewer findings below. Address each one: accept and change, or reject with reasons (log both).
Then gate 2: write DECISIONS.md (D-1…), CONSTANTS.md, FAILURE-MODES.md and the threat model (attacker-controlled fields → which code may read them), plus the decision engine as an ordered rule table with `reads` sets. Then the implementation plan as vertical slices; a full end-to-end sample run comes before polishing any single part.
[paste Codex findings]

---
## 04 · Build slice 1: end-to-end skeleton (Claude Code, auto-accept)
Build the thinnest end-to-end path: input reader → run_agent() (Responses API tool loop with read-only evidence tools the model chooses between, ending in a submit_* tool whose output a deterministic gate checks against the engine's private answer, step cap, strict schema, retry-once, escalation fallback; NOT single fixed LLM calls) → pure decide() → validated atomic CSV writer. Content-addressed cache + `--from-cache` replay. Cost tracker with hard stop. Tests: CSV contract, gate tests (made-up IDs, unseen evidence, injected text, future citations rejected; model fixes an omission after a diff; third rejection falls back), transport tests (budget stops before the call, circuit opens after 3 errors, truncated cache tail survives, replay == live), no-partial-write, function-size cap (60 lines), tool-loop trace test (rows show varied tool sequences), replay-identical, injection isolation, ablation per rule, tie-break where every criterion disagrees, a literal-grep anti-overfit test.
Follow orchestrate-core §9: engine first; tools return ingredients only; seen sets; diff-only gate, max 3 submissions then engine fallback; guard-wins for any model classification; budget reservation, own retry, circuit breaker; payload-hash cache with offline mode; per-row traces; `audit --case X --explain`.
Done when: full sample run completes; `pytest -q` passes; replay is byte-identical. Show the commands and their output.

---
## 05 · Noise floor + baseline (Claude Code)
Run 30 sample rows twice cold (cache bypassed). Report label flips per field = noise floor; record it in CONSTANTS.md (MEASURED). Then the full sample baseline: field-level accuracy, confusion per class, cost/row, cached-token ratio. Commit as BASELINE. No changes yet.

---
## 06 · Iteration protocol (Claude Code, standing)
From here every change follows templates/CHANGELOG-RECORD.md: ceiling first; field-level metric; diff the FULL output after any core/prompt change; blast radius; counterfactual on the same backend; verdict. Changes smaller than the noise floor are not evidence. Reject wide blast radius with small gain and log the rejection. Never tune a threshold to one row. Fix class boundaries with written definitions + contrastive examples in the prompt. Report each change as its record.
Next target: [largest error class from the confusion matrix].

---
## 07 · Independent attack (Codex in its ORCA worktree, after pulling the builder's commits; Claude idle during this turn)
Use codex-review. Run passes SPEC, CONTRACT, BOUNDARY, OVERFIT, ADVERSARIAL, DOCS. Write failing-first tests in tests/adversarial/. Every bug needs a repro command. Report in the skill's format.
→ Paste the findings into Claude Code: "Independent review findings below. Reproduce each one first. Fix the confirmed ones with change records; reject the others with reasons."

---
## 08 · Freeze + interview drill
Claude Code: "Evidence-gated final audit on the frozen files. No scores, percentages or rank predictions. Re-derive every number in the docs from the live repo (test counts especially). Confirm code.zip, output.csv and log.txt tell the same story. Run the spec-reviewer subagent. Fill INTERVIEW.md's opener from the real numbers. End with TECHNICAL FREEZE and the three remaining non-code actions ordered by value."
Then: "Use the adversary subagent in judge mode. Ask me the 12 questions one at a time and score each answer." Do 2 full rounds out loud.
