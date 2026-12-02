# Timeline

## Pre-event (Dec 2 → Dec 11)
| Day | Do | Done when |
|---|---|---|
| Dec 2-3 | Install Codex CLI + Claude Code; confirm GPT-6.2 Sol/Astra access on the credits account (or personal key for the dry run); verify `.codex/config.toml` keys against the docs | `codex` and `claude` both start in a test repo with this kit |
| Dec 4-5 | **Dry run in ORCA** (prompts/PREP.md P1) on your Oct repo (Claude worktree + Codex worktree, one handoff each way, then read log.txt for clean turns): prompts 02 (Codex plan review), 07 (Codex attack). Measure what Codex finds that Claude missed | ≥1 real reproduced finding, or a decision that the reviewer role isn't worth it |
| Dec 6 | Audit Oct code zip against orchestrate-core §8: list what cost the 6.6 points | written list |
| Dec 7, 9, 11 | **Mock interviews** (adversary judge mode, or a friend), 30 min, out loud, Oct repo | each round scored; the weakest answer rewritten |
| Dec 10 | Run prompts/PREP.md P2: throwaway Responses API tool-loop + gate prototype with gpt-6.2-sol + strict schema, to learn the API quirks (cached tokens, reasoning items, errors) | script runs; quirks noted in CLAUDE.append.md Gotchas |
| Dec 11 | Rest. Re-read the rules page. Charge, sleep | |

## Event day: order, not clock
No hour targets. **Build until 5 PM IST, then package and submit. The interview comes after, in its own window, fresh.**

| # | Step | Gate | Who | Output |
|---|---|---|---|---|
| 1 | Setup | 0 rubric | you | rules checked (README list), kit installed + committed, ORCA worktrees created, log.txt path confirmed |
| 2 | Spec | 1 plan | Claude (01) ∥ Codex (02b independent spec + oracle) → Codex (02) | SPEC.md diffed with SPEC-codex.md, plan reviewed |
| 3 | Architecture | 2 | Claude (03) | DECISIONS/CONSTANTS/FAILURE-MODES/threat model |
| 4 | First end-to-end run | 4 implement | Claude (04) | engine + loop + gate + cache + tests, whole sample through |
| 5 | Baseline | | Claude (05) | noise floor + field-level baseline |
| 6 | Iterate | 3 robustness | Claude (06) ∥ Codex (07) | change records; adversarial tests. Self-score (gate 7) once along the way |
| 7 | Freeze + package | 5, 9 | Claude (08) + simplifier + spec-reviewer | at 5 PM: stop features; clean-room package, re-run, byte-compare, submit |
| 8 | Interview | 8 | you | after submission, rested |

Only rule on order: get one full end-to-end run (step 4) before polishing any single part.
