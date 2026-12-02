# Oct 2026 audit (BeforeCOOK, "Ghost Data Still Exists"): gaps to fix on Dec 12

Score: 81.5 (#50). Transcript 9.5 · Interview 19.5 · CSV 29.1 · Code 23.4.
## Oct leaderboard reality (top 10, from the official board)
| Stage | Ours | Top-10 avg | #1 (88.6) | Ours vs top-10 avg |
|---|---|---|---|---|
| Transcript /10 | 9.5 | 9.17 | 8.8 | +0.3 |
| **Interview /30** | **19.5** | **25.89** | 25.8 | **-6.4** |
| Output CSV /30 | 29.1 | 28.11 | 28.8 | +1.0 (above all 10) |
| Code /30 | 23.4 | 23.61 | 25.2 | -0.2 |
| Total | 81.5 | 87.0 | 88.6 | |
- The interview is the gap: top-10 range 24.6-27.0. An average interview alone puts us ~7th-8th.
- Code fixes are worth ~1-2 pts vs the field (top-10 range 21.9-25.2), not ~6. Still worth doing: #1 had the best code score.
- #1 beat #2 by 0.1; #10 was 2.8 behind #1.
- Dec target ≈ 89: transcript 9.4 · interview 26.0 · CSV 29.0 · code 24.5 = 88.9.

Audited against HackerRank's published rubric on 2026-12-02 (repo commit 580b24b).

## Gap 1: no agent loop (code: agent architecture, 30% of the code score; ~1-2 pts vs the field, see above)
- No `tools`, `tool_choice`, `stop_reason` or step loop anywhere in `agent/`, `main.py` or `llm_client.py`.
- The model is called in 2 places: `intent.py:100` (batch intent classification) and `png_vlm.py:112` (image extraction). Each is a single `LLMClient.complete()` call inside a fixed pipeline (`pipeline.run → audit_case`).
- The only agentic piece (investigator, E2) was rejected (0 of 126 proposals accepted), so the shipped code has none.
- **Fix:** keep the deterministic core; put evidence gathering behind 2-3 tools the model calls in a loop (May #1 pattern: one agent, one tool).

## Gap 2: oversized code (code: engineering rigor 15% + readability)
- 11.5k lines of Python; about half analysis/eval (`analysis/profile_dataset.py` 1,417 lines; `evaluation/main.py` 886).
- Long functions: `write_reports` 368 lines, `attribute` 242, `_to_observations` 120, `build_evidence_index` 92.
- Type hints were good (339/367 functions have return hints). Keep that.
- **Fix:** 60-line function cap enforced by a test; profiling/analysis out of the shipped code; the decision path findable in 2 minutes.

## Gap 3: interview clarity (interview: clarity 20%, depth + ownership 40%)
- `INTERVIEW_FACTS.md` was an accurate 84-line table of internal codes (C0, E1-A, A2, R6-R5…). Prep from it pushes spoken answers into jargon. (Inference: the actual Oct questions aren't recorded.)
- No good answer existed for "how is this an agent?" (see Gap 1).
- **Fix:** three-line plain-language cards per topic (templates/INTERVIEW.md); no internal IDs out loud.

## Keep (these were strengths)
Deterministic core · content-addressed cache with offline replay · no-dataset-literals test · coupling probes · security audit (7 quadratic regexes fixed) · model-failure exit code (C0) · CONSTANTS provenance · change records with rejections.
