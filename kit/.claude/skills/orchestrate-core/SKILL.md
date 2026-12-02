---
name: orchestrate-core
description: Engineering principles for building the Orchestrate submission's agent. Use when designing or changing the agent loop, tools, prompts, decision rules, output writer, caching, or evaluation.
---

# Orchestrate core engineering

## 1. Architecture: deterministic core, LLM perception layer
- The model returns a typed **observation record** (enums, booleans, ranked candidates, evidence ids). It never returns the binding answer.
- Pure functions apply an **ordered rule table**. Record the winning rule plus every rule that fired.
- Each rule declares a `reads` set (which record fields it may read). Enforce it in a test.
- Two seam tests are mandatory:
  1. **Injection isolation**: attacker text cannot reach a rule whose `reads` excludes that field.
  2. **Ablation**: degrade each declared input; the rule must stop firing. If nothing changes, the input is decorative. Remove it or explain why.
- Say "deterministic given the perception record", not "deterministic".
- Simplest thing that works. Every component must name the failure it prevents. Delete components that can't.

## 2. Agent loop (MANDATORY: Oct lost the 30% "agent architecture" slice here)
Oct audit: the model was called in 2 places (batch intent, image extraction), each a single call in a fixed pipeline. No tools, no loop. The rubric calls that "a hardcoded workflow with LLM calls".
Dec rule: evidence gathering goes behind 2-3 tools the model calls in a loop (e.g. search_evidence, read_record, lookup_identity). The model decides which tool, which arguments, how many calls, and when to stop. Code still makes every final decision on the observation record it returns. A loop that exists but is never really used doesn't count: the trace must show varied tool sequences across rows.

**Default shape (every audited winner; Oct #1 on our exact Oct task, see WINNERS-AUDIT.md):**
read-only tools → model loop (`tool_choice=required`, call cap, budget) → final answer as a `submit_*` tool with a strict schema → deterministic engine computes its own answer privately → gate diffs, repairs or rejects. The model never sees the engine's answer. If the model-first version fails, keep the model as the investigator and move the rules into the gate. Don't remove the model.
- Raw Responses API tool loop in one readable named function (`run_agent(row) -> ObservationRecord`).
- The model chooses tools, arguments, how many calls, and when to stop. Code supplies: step cap, final-answer schema, fallback.
- Prefer a workflow (fixed chain) where steps are predictable, and an agent loop only where they're not. Write down which and why in DECISIONS.md.
- At each step the agent gathers ground truth from tool results. It never reasons from nothing.

## 3. Tool design (agent-computer interface)
- Few tools for high-impact jobs. Don't wrap every function. Merge chained steps into one tool.
- No overlapping tools. If a human can't pick the right tool, the model can't either.
- Unambiguous parameter names (`transaction_id`, not `id`). Strict input schemas. Poka-yoke the arguments.
- Descriptions are written like docs for a new teammate: what it does, input format, edge cases, **what a no-match returns** (an empty list, not an error).
- Return high-signal, human-readable fields. Paginate or truncate with sensible defaults. Errors say how to fix the input.
- Fence untrusted content as data with an unguessable nonce. Escape fence tokens. Log a hash, not the content.

## 4. Context and prompts
- Right altitude: specific enough to steer, no brittle if-else prose. Start minimal, add lines only for observed failures.
- Resolve class boundaries with **written definitions + 2-3 contrastive examples** (BAD/GOOD), not threshold tuning.
- Stable prefix first (developer message: instructions + schema + definitions), row data last. That makes it cacheable. Verify cached tokens in `usage`.
- Never edit earlier turns of a running conversation (GPT-6.2 drops reasoning items).

## 5. OpenAI runtime specifics (GPT-6.2 Sol)
- `model="gpt-6.2-sol"`, Responses API, `reasoning.effort` default `medium`. Use `high` only for rows the router flags as borderline.
- Structured Outputs: strict JSON schema, all labels as enums, `additionalProperties: false`.
- Omit temperature/top_p/logprobs (unsupported). The model is not deterministic, so **measure the noise floor**: re-run 30 rows cold, count label flips. A change smaller than the noise floor is not evidence.
- Cost tracker per row, with a hard budget stop below $100. Log tokens (input / cached / output / reasoning).

## 6. Per-row safety and output
- Per row: run → validate schema → retry once on violation → on any other exception log the traceback and write an honest escalation row → continue.
- Failure dispositions declared up front: ABORT (silently wrong output), DEGRADE (named, counted), FAIL ROW.
- Checkpoint/resume. Content-addressed cache: `sha256(input bytes + prompt_version + model)`. `--from-cache` replays with zero API calls. Assert-identical gate.
- Write output via stdlib csv: exact columns and order, all fields quoted, UTF-8, byte-exact echo of input columns. Validate the whole file before an atomic rename. Never write a partial file.
- Detect file types from magic bytes, not extensions.

## 7. Evaluation and anti-overfitting
- The sample set is evidence about the domain, not the spec.
- Before any change: compute the **ceiling** (rows this gap can possibly fix).
- Change record for every change (templates/CHANGELOG-RECORD.md). Diff the FULL output after any core or prompt change.
- Reject: wide blast radius with small gain; any threshold changed to fix one row; anything whose honest justification is "improves sample accuracy".
- A test greps the code for sample literals (ids, names, amounts). It must find none.
- Errors split into Class A (our code: free to fix and re-run from cache) and Class B (model misperception: costs a paid re-run, so batch the fixes).
- A 5-25% miss that is directionally right across many rows usually means one systematic bug. Look for that before patching rows one by one.
- Gates. Hard: schema valid, 0 parse failures, 0 ungrounded citations, cached rerun identical, seam tests pass. Review: labeled regression ≥2 rows, high churn for tiny gain, a safety rule stops firing, distribution collapses to one label.

## 8. Code-zip quality (Oct: 23.4/30, the target is 27)
- README that runs from a fresh venv in ≤3 commands. Pinned deps. `.env.example`, no keys.
- Tests: unit tests for every rule, the tie-break test where every criterion disagrees, seam tests, the replay-identical test, the CSV contract test.
- Small named modules: `perception/`, `decide/` (pure), `io/`, `agent/`. No dead code, no TODOs, no commented-out blocks.
- **Function cap: 60 lines.** Oct had 368/242/120-line functions. A test fails the build on any function over 60 lines in shipped code.
- **Lean zip (~3-4.5k lines; winners shipped 2.7k-4.5k).** Oct shipped 11.5k lines, about half of it analysis/eval tooling (one profiling file was 1,417 lines). Judges grade only visible code; extra code buries the decision path. Ship: agent + core + tests + one eval script. Keep profiling/analysis out of `code/` (or out of the zip if the rules allow).
- A reviewer must find the entry point → agent loop → decision function → writer in under 2 minutes. Name that path in the README's first screen.
- Ship DECISIONS.md, CONSTANTS.md, FAILURE-MODES.md and the cache.
- Key evaluation numbers go in Markdown prose (README + evaluation report), not only in .json/.csv.
- Package from an explicit inclusion list; unzip into an empty dir, install, re-run, byte-compare output, scan for secrets.
