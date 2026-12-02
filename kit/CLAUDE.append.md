

# --- Orchestrate strategy (appended; AGENTS.md above stays authoritative) ---
Keep logging to log.txt per AGENTS.md every turn, unprompted.

## Commands
- Tests: `python -m pytest -q`  · one file: `python -m pytest -q tests/<file>.py`
- Lint/format: `ruff check . && ruff format .`
- Full sample run: `python main.py --input <sample> --out out/sample.csv` (fix once the entrypoint exists)
- Replay from cache (no API): `python main.py --from-cache --out out/replay.csv`

## Non-negotiables
- Model describes, code decides. The LLM never produces a final number or label; pure functions do.
- Never gate logic on a model-written free-text field. Use enums or booleans.
- No rule, threshold or constant keyed to a sample row, id or literal. Every rule cites a spec line or domain logic in DECISIONS.md.
- Every change follows CHANGELOG-RECORD.md (ceiling → claim → blast radius → counterfactual → verdict). Log rejections too.
- Revert any change that contradicts a labeled sample row, even if it is internally consistent.
- Every constant goes in CONSTANTS.md with provenance (MEASURED / SPEC / STANDARD / BOUND / JUDGEMENT).
- Never write a partial output.csv. One valid row per input row; failures become honest escalation rows.
- Numbers in docs are re-derived from the live repo, never recalled.
- Show evidence: the command you ran and its output. "Tests pass" alone is not evidence.

## Gotchas
- Runtime model is OpenAI `gpt-6.2-sol` via the Responses API (tool calling needs Responses). Put stable instructions in a developer message at the start of `input` so they cache; do not edit history mid-conversation (it drops reasoning items). Omit temperature/top_p.
- Codex reviews in its own ORCA worktree. Its findings arrive pasted here; fix them in this session.
- log.txt is shared across worktrees: one agent mid-conversation at a time.
