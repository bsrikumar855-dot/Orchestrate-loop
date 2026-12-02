# Winners' repos audited (2026-12-02)

Same audit as OCT-AUDIT.md, run on public top-finisher repos. Patterns only: the Oct #1 repo is
source-available under a no-reuse license, so nothing here copies its code. Write your own implementation.

| Repo | Result | Python LOC | Tool loop | Final answer | Tests |
|---|---|---|---|---|---|
| saai-syvendra/hackerrank-orchestrate (May) | #1 / 12,885 | 2.7k | 1 tool (search/read/grep), ≤8 calls | structured decision | 0 |
| srshriv/Multi-Modal_Evidence_Review_System-Orchestrate_Winner (Jun) | #1, 72.5/100 | 2.7k | `inspect_image`, `lookup_evidence_requirement` | `submit_verdict` tool | 0 |
| sumyuck/buy-or-wait-ai-agent (Sep) | 5th | 4.5k | yes | n/a | 41 |
| G26karthik/ghost-data-still-exists (Oct, by G Karthik Koundinya) | #1 / 4,650 | 3.6k | 8 read-only tools, `tool_choice=required`, ≤24 calls | `submit_plan` tool → gate | 58 |
| **bsrikumar855-dot/BeforeCOOK (Oct, ours)** | **#50** | **11.5k** | **none** | n/a | many |

## Same task, different choice (Oct)
Both teams found that a model-first investigator failed (theirs 0/24; ours 0 of 126 proposals accepted).
- Oct #1: moved the rules into a deterministic engine **and kept the model as a tool-using investigator**. The engine computes a private plan; a gate diffs the model's `submit_plan` against it and repairs or rejects.
- Ours: removed the model from the loop. Result: no agent for the rubric's 30% "agent architecture" slice, and no answer to "how is this an agent?".

## Patterns to adopt
1. **Read-only tools → model loop → `submit_*` tool → deterministic gate.** The model investigates and proposes; code computes its own answer privately; the gate compares, repairs or rejects. The model never sees the engine's answer.
2. **Final answer is a tool call** with a strict schema (`submit_plan` / `submit_verdict`), not free text.
3. **Loop controls in config:** max tool calls, budget in USD, timeout, workers, cache. All set from env vars.
4. **Tests on the loop itself:** injected source text, made-up resource IDs, future-dated citations, budget/circuit breaker, cache replay.
5. **~3-4.5k lines total.** One module per stage, named by role.
6. **Numbers in Markdown prose.** Oct #1 states the code judge reads Markdown and ignores .csv/.json/.log (his claim, unverified). Cheap insurance: put the key evaluation numbers in README/evaluation-report prose.
7. **Package from an explicit inclusion list**, unzip into an empty dir, install from declared deps only, re-run, byte-compare output, scan for secrets.
8. **Report uncertainty by ID** (e.g. the ties a tie-break decided), and list limitations in the README.
9. Tests are not what won (May #1 and Jun #1 shipped 0). Robust code paths are.
