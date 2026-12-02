# Orchestrate Kit: Dec 12, 2026 (target: #1)

Locked plan. Oct baseline: 81.5 (#50). Transcript 9.5 · Interview 19.5 · CSV 29.1 · Code 23.4.
Targets: Transcript ≥9.4 · **Interview ≥26** · CSV ≥29 · **Code ≥24.5** → about 89 (Oct #1 was 88.6).

## Roles (do not blur)
| Agent | Model | Job | Touches |
|---|---|---|---|
| Claude Code | Opus 5.5 (effort high; xhigh for core/boundary bugs) | **Primary builder**, owns log.txt transcript | main checkout |
| Codex | GPT-6.2 Astra (review) / Sol (bulk tests) | **Independent reviewer + adversary**: never saw the reasoning | separate ORCA worktree, read-mostly |
| Submission runtime | `gpt-6.2-sol` via Responses API ($100 credits) | perceives/extracts/writes text; code decides | n/a |
| Claude.ai (this chat) | Opus 5.5 | prompt relay, verify reports, interview drills | n/a |

One writer per source file. Codex findings come back as text and get pasted into the Claude Code session; fixes happen there. Both agents' turns land in the shared log.txt, one agent at a time.

## Install (event day, after unzipping the starter repo)
```bash
# 1. NEVER overwrite starter CLAUDE.md (@AGENTS.md import drives log.txt). Append only:
cat kit/CLAUDE.append.md >> CLAUDE.md
# 2. Claude Code assets
mkdir -p .claude && cp -r kit/.claude/skills kit/.claude/agents .claude/
cp kit/.claude/settings.json .claude/settings.json   # merge by hand if starter ships one
# 3. Codex assets (do NOT touch starter AGENTS.md)
mkdir -p .agents .codex && cp -r kit/.agents/skills .agents/ && cp kit/.codex/config.toml .codex/
# 4. Templates
cp kit/templates/*.md kit/OCT-AUDIT.md kit/WINNERS-AUDIT.md .
# 5. Commit .claude/ and .agents/ so every ORCA worktree gets them
git add .claude .agents .codex CLAUDE.md *.md && git commit -m "Add agent kit"
```
Worktrees: create them in ORCA (Claude Code → builder worktree, Codex → reviewer worktree). No manual `git worktree add`.
Then paste prompt 01 in `prompts/PROMPTS.md` as the first Claude Code message.

## ORCA + shared log.txt rule
- Past starters' AGENTS.md logs every turn to ONE file outside the repo: `$HOME/hackerrank_orchestrate/log.txt`. Every worktree and both agents append to it. Check the Dec AGENTS.md path on day 1.
- **One agent talks at a time.** Claude finishes its turn → hand off to Codex → Codex finishes → back. Parallel only for silent work (test runs). Concurrent appends can interleave and garble the transcript.
- Codex review turns landing in log.txt is good: it shows iteration and verification.
- Worktrees are fresh checkouts: gitignored `.env` is missing. Export `OPENAI_API_KEY` in the shell, not only in `.env`.
- Accept Claude Code's folder-trust prompt in each worktree, or `.claude/settings.json` hooks won't run.
- After the first handoff on Dec 12, open log.txt and check it reads cleanly.

## Check on Dec 12, before anything else
- [ ] Rules: is a second AI tool allowed? Confirm the log.txt path in AGENTS.md (shared across worktrees?).
- [ ] Is pre-written generic scaffolding allowed? (This kit is prompts/skills/templates only, with no task code.)
- [ ] Which OpenAI models the $100 credits cover. Pin the model id in CONSTANTS.md.
- [ ] Exact output.csv columns/order from AGENTS.md / problem_statement.md.

## Files
- `CLAUDE.append.md`: short standing rules (Claude Code)
- `.claude/skills/orchestrate-core`: engineering principles for the submission's agent
- `.claude/skills/principal-architect`: design review, failure modes, ADRs, complexity audit
- `.claude/skills/top-finishers`: podium by edition, HackerRank rubric sub-weights, how #1-#3 got there
- `.claude/skills/claude-code-max`: how to drive Claude Code (Boris Cherny + official docs)
- `.claude/agents/`: spec-reviewer (read-only), adversary (read-only), simplifier
- `.claude/settings.json`: hooks (format on edit, tests on Stop) + deny rules
- `.agents/skills/`: the same core skills for Codex, plus `codex-review`
- `.codex/config.toml`: Codex defaults
- `templates/`: DECISIONS.md, CONSTANTS.md, CHANGELOG-RECORD.md, FAILURE-MODES.md, INTERVIEW.md
- `prompts/PREP.md`: P1 ORCA dry run (Dec 4-5), P2 Responses API tool-loop prototype (Dec 10)
- `prompts/PROMPTS.md`: 01 kickoff → 08 freeze + interview drill, in order
- `TIMELINE.md`: pre-event days + event-day step order (build until 5 PM IST, then submit; interview after)
- `DUAL-AGENT-PLAYBOOK.md`: Claude + Codex at full capacity: per-phase split, independent spec/tests/oracle, bake-off, handoff protocol, effort ladder, rate limits
- `OCT1-TEARDOWN.md`: full reverse-engineering of the Oct #1 repo (data flow, 8 tools, gate, reliability, tests, README). Patterns only
- `WINNERS-AUDIT.md`: winners' repos audited; default architecture (tools → loop → submit → gate)
- `OCT-AUDIT.md`: the three Oct gaps (no agent loop, oversized code, interview clarity) and what to keep
