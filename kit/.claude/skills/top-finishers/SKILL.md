---
name: top-finishers
description: What HackerRank Orchestrate #1-#3 finishers did and recommend, plus HackerRank's published rubric sub-weights and top-10/top-50 analysis. Use at gate 0 (rubric), when choosing architecture, before freeze, and for interview prep.
---

# Top finishers: what got them there

Evidence level: public posts, repos and HackerRank's own analysis. These describe what winners did, not proof of what caused the win. October 2026 winners' write-ups were not found.

## Podium by edition
| Edition | Task | #1 | #2 | #3 |
|---|---|---|---|---|
| May 2026 | Support triage (HackerRank/Claude/Visa corpora), 12,885 registered | Saai Syvendra | Bhavya Khatri | n/a |
| Jun 2026 | Multimodal damage-claim verification | Sristee Shrivastava | Hitakshi Arora | Swayam Mishra |
| Aug 2026 | WhatsApp notification router (notify/digest/mute), 1,983 finished interview | Mrinal Desai (84.2) | Caleb Andersen | Rifqi Haikal (83.0; top 3 within 1.2 pts) |
| Sep 2026 | Buy or Wait? | Sunny | Shaurya Gupta | Vaivaswat Dubey |
| Oct 2026 | Ghost Data Still Exists | not found | | |

## HackerRank's published rubric (sub-weights)
Final = 0.10 Chat + 0.30 Interview + 0.30 CSV + 0.30 Code. Ties break: Interview → Code → CSV → Chat.

**Code zip** (scored on observable code; README claims and comments don't count)
- Agent architecture 30%: a real agent (tool-calling loop, model-driven routing), not a hardcoded workflow wrapping LLM calls
- Prompt & tool craft 30%: role, constraints, structured output, refusal conditions in system prompts and tool descriptions
- Robustness 25%: guardrails, retries, iteration caps, output validation, retrieval quality
- Engineering rigor 15%: modularity, type hints, env-based secrets, function size

**Output CSV**: per-row accuracy vs a golden set, including the justification + a separate safety score on adversarial rows. **A correct label with a weak justification is capped around 70.**

**Chat transcript**: direction & architecture ownership 35% · technical specificity & constraints 25% · iteration & verification 25% · safety/edge-case awareness 15%.

**Interview**: technical depth & ownership 40% · problem understanding & judgment 25% · communication clarity 20% · honesty & self-awareness 15%.

## What separated the top (HackerRank's own data)
- Balance beats peaks: all top 10 were top-quartile on all four signals. Ranking by CSV alone recovered only 12 of the top 50.
- Signals barely correlate (max Spearman 0.45; interview is the least correlated with anything). The interview needs its own preparation; good code won't carry it.
- The dominant top architecture was **a single agent with retrieval/tools + guardrails**, not multi-agent.
- Across 200 top-50 entries (4 editions): ~46% single agent with tools/RAG, 35% model-assisted pipeline, 14% multi-agent.
- Claude Code was the most common harness in the top 50 every edition (7 of the top 10 in May), but HackerRank attributes the wins to behavior, not the tool.
- Behaviors: planned before coding, set explicit constraints up front, iterated against sample data and inspected outputs, treated the AI as an engineering partner.
- Interview: top candidates named the retrieval type, why it was chosen, where it sits, and how it fails; cited specific regressions and reverted changes; used ownership language ("I chose X because…"). Weaker ones said "Claude built the pipeline".
- Concrete safety: deterministic gates the LLM cannot override, explained mechanically, not as intentions.

## How individual winners got there
**May #1 (Saai Syvendra): one agent, one tool**
- Rejected per-company multi-agent routing. One agent + one read-only tool (semantic search / full-file read / exact grep).
- Cheap cases (pleasantries, injection, off-topic, empty) were handled by rules before the agent ran; a small model tagged the product area; the big model only saw tickets that needed reasoning.
- Hybrid BM25 + vector with rank fusion and rerank, deterministic chunking. A pattern he had already used at work.
- Injection check as middleware before the model, multilingual included.
- Citations must be files actually opened this turn; no read means escalate.
- Defined "good answer" and "proper escalation" before building. Interview prep = knowing why every component exists.

**June #3 (Swayam Mishra): the vision model only describes; plain code decides**
- Saved model observations replay offline through the decision logic (no API).
- Every output column traces to a rule. Injected text in images can confuse an observation but can't reach the deciding code.
- History can add caution but can't flip a verdict alone.

**Aug #1 (Mrinal Desai, 84.2): "let the model describe, let deterministic code decide"**
- Router had to survive prompt injection, multimodal inputs, history and deterministic policies with structured outputs.

**Aug #3 (Rifqi Haikal, 83.0, a medical doctor): scoping**
- The key 24h skill is deciding quickly what NOT to build.

**May #2 (Bhavya Khatri): the loop is the work**
- Judging covered the agent, the tickets, tool direction and a live defence; designing the loop is the skill.

**Sept #1: compounding across editions**
- Progressed June #42 → Aug #15 → Sept #1 over three editions. Lesson: treat each edition as a post-mortem to fix the weakest stage.

## Translation for Dec 12 (apply these)
1. **Code (Oct 23.4):** a real tool-calling loop where the model chooses tools and when to stop. Strong tool descriptions and system prompt with refusal conditions. Retries, caps and validation visible in code. Type hints, small functions, env secrets. The README doesn't earn points, so put the effort into code.
2. **CSV:** justifications cite evidence + state uncertainty + say what triggered review, or correct rows get capped near 70. Score the safety rows separately.
3. **Interview (Oct 19.5):** 40% is depth + ownership. Use "I chose / I rejected / I reverted" with numbers. 15% is honesty: name limits first.
4. **Transcript:** show you leading: constraints, rejected AI proposals, verification steps.
5. Single agent + guardrails. Add a second agent only if you can name the failure it prevents.
6. Write down what you will NOT build in hour 1 (DECISIONS.md "Out of scope").
