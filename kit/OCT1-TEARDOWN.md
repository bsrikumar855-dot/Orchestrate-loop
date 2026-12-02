# Teardown: Oct 2026 #1, "Ghost Data Still Exists" (G Karthik Koundinya)

Repo: github.com/G26karthik/ghost-data-still-exists · 1st of 4,650 · built with Codex · read 2026-12-02.
License: source-available, read-and-learn only. **This file describes the design in our own words. No code was copied; don't copy any into a submission.**

---

## 1. One-paragraph summary
A deterministic engine computes the answer for every case. A GPT model then independently investigates the same case through 8 read-only tools and must submit a plan. A gate accepts the plan only if it matches the engine's private answer exactly (after mechanical sort and renumber). Otherwise it returns a diff and the model gets two more tries; on the third rejection the engine's row ships with a fallback flag. Result: 503/518 first submissions matched, 15 fixed after a diff, 0 fallbacks, total model cost USD 0.47.

## 2. Size and shape
| Part | Lines | Role |
|---|---|---|
| `ghost/evidence.py` | 437 | Every source format → one `Observation` record |
| `ghost/agent.py` | 422 | Transport (cache, budget, retries, circuit breaker) + the tool loop |
| `ghost/agent_tools.py` | 378 | 8 tool schemas, tool implementations, the gate |
| `ghost/state.py` | 237 | Resource state at the audit cutoff |
| `ghost/activity.py` | 236 | Worker-timing correlation for anonymous records |
| `main.py` | 204 | Batch run, single-case `audit --explain`, HTTP `serve` |
| `ghost/validate.py` | 116 | Output contract checker (also used inside the gate) |
| `ghost/llm.py` | 99 | Small cached client for the two non-agent model tasks |
| `ghost/planner.py` | 84 | The engine's plan: one row per case |
| `ghost/policy.py` | 77 | Category × state → finding / remediation / verification |
| `ghost/identity.py` | 67 | Current + historical identifier index |
| `ghost/intake.py`, `vision.py` | 57 + 53 | Request classification, screenshot transcription |
| `tests/` | 917 | 63 tests (24 on the agent loop) |
| `evaluation/` | 197 | Scorer + timing diagnostic + 5 synthetic cases |
| **Total Python** | **~3.6k** | 4 pinned deps: openai, pypdf, pytest, httpx |

One module per pipeline stage, named by job. No `utils`, no `helpers`, no analysis folder in the shipped code.

## 3. Data flow (end to end)
1. **Load** requests, identities, audit log, evidence manifest, rules, worker activity.
2. **Vision (model, cached):** each screenshot is transcribed into a strict schema of visible fields only, with nulls for anything not visible. The prompt forbids inventing IDs or verdicts. Every record must carry a visible ID or the run fails.
3. **Intake (model, cached, batches of 25):** the model classifies whether each request authorizes deletion and must return a verbatim quote from the text. A **regex guard** classifies the same text. **If the model and guard disagree, the guard wins** and the disagreement is logged. Quotes not found verbatim are logged too.
4. **Evidence:** PDFs, screenshots (via step 2), logs, JSON, SQL snapshots → identical `Observation` records (resource, system, fields, link tokens, captured_at, recorded_at, scope). SQL runs in an in-memory SQLite with dangerous operations denied. A coverage table makes a source that yields nothing visible as a zero.
5. **Identity:** a person = a set of tokens (user ID, current email, email hash, phone, old emails from the audit log, and SHA-256 of each old email). The index **raises if one token maps to two people** (fail closed).
6. **Worker correlation (global):** anonymous rows are matched by the worker's fixed timing offsets. Assignment runs **across samples and eval together** so one worker action can't be claimed twice. Ties are marked ambiguous, never guessed silently.
7. **State at cutoff:** for each linked resource, the latest readback captured *and* recorded at or before `audit_at`. Later recreations are excluded.
8. **Policy:** a fixed table from category and state to (finding, remediation, verification). It is checked against the dataset's rules file at load, so a mismatch fails the run.
9. **Engine plan:** findings cite evidence; remediation and verification are future work (empty citation) when INCOMPLETE; verifications cite readbacks when COMPLETE. Status = INCOMPLETE if any finding.
10. **Agent run (section 4)** → gate → final row.
11. **Validate** the whole CSV mechanically (coverage, sort, schema, numbering, operation/state pairs, citations exist and predate the cutoff) → write.

## 4. The agent loop: how it's built
**Model and cost:** small model (`gpt-6-luna`), reasoning effort `low`, 2,600 max output tokens, 8 parallel workers. Config comes from env vars and is validated at startup (unknown model or non-positive limits → error).

**Request shape:** Responses API, `tool_choice="required"`, `parallel_tool_calls=False`, strict tool schemas, a strict JSON schema for any final text. The model's first user message is only `{case_id, reported_status, audit_at}` plus flags.

**Prompt:** one fixed protocol prompt (role, 5-step protocol, hard constraints) plus **conditional suffixes** added only when the case is flagged *ambiguous worker tie* or *unresolved resource*. The prompt version string changes with the suffixes, so caching stays correct.

**The 8 tools (all read-only except submit):**
| Tool | Design choice worth noting |
|---|---|
| `classify_request` | Must be called first (enforced by the loop). Non-deletion ends the case immediately |
| `resolve_subject` | Returns user ID and **counts** of token types, never raw PII |
| `find_linked_records` | Returns resources with category, source file and *link basis* (which token types linked it, or "inferred by worker batch") |
| `read_resource_state` | Empty `resource_id` = read all linked states in one call (saves tool budget) |
| `correlate_worker_batch` | Assigned delete, candidates, timing offsets, ambiguity flag |
| `inspect_evidence` | ≤20 quoted records, fields clipped at 500 chars with a visible "[clipped]"; values labelled as quoted data |
| `policy_lookup` | Returns one policy entry and allowed operations, **never resources or a plan** (so the model must assemble the plan itself) |
| `submit_plan` | Plan + notes (rationale, optional alternate candidate with distinguishing evidence IDs, unresolved issues) |

**Loop controls:** 24 tool calls per case (26 when flagged); `case_id` must match; tool errors return `{"error": ...}` to the model instead of crashing; non-deletion short-circuits.

**Grounding ("seen" sets):** every tool result records which resources, evidence IDs and categories the model was actually shown. The gate rejects any step that uses a resource, citation or category the model **never received from a tool**. This is the anti-hallucination mechanism, and the tests cover it.

## 5. The gate: the key idea
- Canonicalize the proposal: **sort and renumber only**, never repair content.
- Validate it with the same contract checker as the final CSV.
- Reject destructive remediation if identity is unresolved.
- Reject unseen resources, evidence or categories.
- Compare with the engine's private plan; any difference returns a **diff by resource and operation** ("missing X", "X.state proposed vs expected", "extra Y"), never the corrected row.
- The model may resubmit twice; a third rejection ships the engine row (`deterministic_fallback`).
- **One escape hatch:** for ambiguous timing ties, the model can propose a different worker candidate if it cites evidence that *uniquely* links it to the person. The gate verifies that independently and recomputes the engine plan with the new link. This is the only path where the model can change the answer.

**Read this honestly:** the accepted row is always the engine's plan (or the engine's recomputation in the candidate path). The model doesn't write the CSV. It earns the agent-architecture score, provides an independent check (97.1% first-try agreement is evidence the engine's answer can be reached from the evidence alone), and resolves ownership ties when it finds distinguishing evidence. A judge may ask "what does the model add?". Defensible answers: independent verification, measured agreement, and tie resolution with distinguishing evidence.

## 6. Reliability engineering (all in code, not docs)
- **Transport:** SDK retries off; own retry (3 attempts, exponential backoff, honours `Retry-After`, retries only 408/409/429/5xx and connection errors).
- **Budget:** estimates each call's cost *before* sending, reserves it, refuses if spent + reserved + estimate > cap. Records real cost after (cached tokens priced separately).
- **Circuit breaker:** 3 consecutive provider errors open the circuit for the run.
- **Cache:** append-only JSONL keyed by SHA-256 of the full request payload (model, effort, prompt version, messages, tools). Tolerates a truncated last line; the two non-agent tasks cache one file per request, written via a temp file. Offline mode raises on a cache miss. A finished run **replays byte for byte with no API calls** (tested).
- **Receipts:** every fresh call logs tokens, cached tokens, cost, response ID and attempts to `usage.jsonl`.
- **Traces:** per case, every tool call with args and result, gate rejections, first-try agreement, fallback reason, latency → `traces.jsonl`. `main.py audit --case X --explain` prints one case's trace.
- **Fail closed:** unresolved identity + destructive step → raise, never ship.

## 7. Tests (63)
- **Agent loop (24):** the clean path; the model fixes an omitted resource after a diff; the gate only reorders and renumbers; a made-up resource is rejected then falls back; a future-dated citation is rejected; injected source text changes nothing; iteration cap; provider fallback; circuit breaker; budget stops before the call; cache survives a truncated tail; pinned-SDK request shape; an ambiguous choice needs distinguishing evidence; replay equals deterministic rows; HTTP endpoint.
- **Submission (25):** every parser; 5 synthetic cases end to end; ordering; the validator rejects bad citations and numbering; malicious screen text is data; request instructions can't change policy; malformed sources warn but keep coverage; the cutoff excludes later recreations.
- **Engine (14):** identity, cutoff, timing offsets, replicas, tombstones, policy, classification.
- CI: GitHub Actions runs pytest on every push. Tests that need the dataset skip without it.

## 8. README as the scoring surface
Order: result badge + certificate → a one-story hook → what it returns (3 verdicts) → how it works (5 stages, one mermaid diagram each, one module each) → tool table → **measured results with caveats in the same section** → **"What failed first" table with numbers** → fixes that came from real failures → "Bounded by design" (every limit stated) → try it offline on synthetic cases → CLI → tests table → how it was built (6 principles) → layout → limitations → what isn't shipped and why.
Notable: every number is in prose and tables (he states the code judge ignores .csv/.json/.log; his claim). Every metric is labelled for what it is ("agreement with the engine, not accuracy"; "29/32 is a fit, not a holdout").

## 9. Process principles he lists
1. The problem statement's contract is the spec; make each scored field checkable locally.
2. Measure the first idea (model-first scored 0/24; that's what moved the rules into code).
3. Samples aren't a holdout; label fits as fits.
4. Fix by source property, never by case ID.
5. Report uncertainty where it lives (29 tie-break links listed by ID).
6. Package like a stranger: explicit inclusion list, clean extract, install from declared deps, re-run, byte-compare, scan for secrets.

## 10. Applying this to Dec 12 (patterns, not code)
| Pattern | Our move |
|---|---|
| Engine answers, agent independently investigates, gate compares | Default architecture (orchestrate-core §2). Build the engine first, the agent second |
| `policy_lookup` returns rules, never the plan | Every tool returns *ingredients*, never the answer, so agreement means something |
| "Seen" sets | Track what each tool returned; reject proposals using anything unseen |
| Diff, don't repair | Gate returns differences; the model fixes; cap at 3 submissions |
| Model + guard, guard wins | Any model classification gets a deterministic guard; log disagreements |
| Verbatim-quote check | Model outputs that claim evidence must quote it; verify by substring |
| Conditional prompt suffixes | Add instructions only for flagged hard cases; version the prompt by suffix |
| Budget reservation + circuit breaker + own retry | Copy the *behaviour* into our own transport |
| Global assignment for shared resources | If the data has shared pools, assign across all cases jointly |
| `audit --case --explain` + `serve` | One-case trace command (interview demo) + a tiny HTTP endpoint (production story) |
| Small cheap model, low effort | Measure first; on his task USD 0.001/case was enough |
| ~3.6k lines, 4 deps, 63 targeted tests | Our budget: ≤4.5k lines; tests on the loop and the gate first |
| Results + caveats + "what failed first" in the README | Fill from DECISIONS.md rejected ideas |

## 11. Where his approach is weaker (interview counter-prep)
- The CSV is always the engine's answer, so the model's contribution to output accuracy is limited to tie resolution. Expect "what does the LLM actually decide?".
- The intake regex guard overrides the model, so multilingual coverage depends on a keyword list.
- The tie-break (earliest activity) is a named heuristic; 29 eval rows rest on it.
- Agreement is measured against his own engine, not ground truth.
If we use the same shape, prepare honest answers to all four.
