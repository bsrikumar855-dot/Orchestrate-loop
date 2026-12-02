---
name: claude-code-max
description: How to drive Claude Code (and Codex) at full capacity during the Orchestrate build, distilled from Boris Cherny's published workflow and the official Claude Code and Codex best-practice docs. Use when setting up sessions, running parallel work, verifying, reviewing, or recovering a drifting session.
---

# Driving the agents at full capacity

## The rule that matters most: give the agent a check it can run
Quality goes up 2-3x when the agent can verify its own work (Boris Cherny). Have it make the change, run the check, read the output, fix, and run again.
Checks here: `pytest -q`, the CSV contract validator, `--from-cache` replay diff, the sample-accuracy script.
Always ask for **evidence**: the command run and its output.

## Plan first
- Shift+Tab → Plan mode for anything non-trivial. Iterate on the plan until it's right, then execute in one pass.
- Have a second session (or Codex) review the plan as a staff engineer before you build.
- When things go sideways, go back to Plan mode and re-plan. Don't push forward.
- Vague area? "Interview me until you could write the spec, then write it to SPEC.md." Then build from a fresh session.

## Effort and model
- Opus 5.5 effort `high` for core logic and boundary bugs. `xhigh` for "why is this row wrong" in code you didn't write. `low` for renames and drafts. `ultrathink` for one hard turn.
- "be ambitious" when you want edge cases plus error states, not the minimal version.
- Codex: GPT-6.2 Astra for multi-file review, Sol for bulk test writing. Reasoning effort `high` for review.

## Parallelism without collisions
- One ORCA worktree per stream: Claude builder, Codex reviewer, optional throwaway experiments.
- The log.txt is shared across worktrees, so only one agent is mid-conversation at a time.
- Never two agents editing the same files. Findings travel as text.
- Expect to abandon 10-20% of side sessions. That's normal.

## Fresh reviewers beat self-review
- A reviewer that never saw the reasoning finds what the author can't. Use the `spec-reviewer` subagent or Codex `/review`.
- Review against the SPEC ("check every requirement and edge case has a test; report correctness gaps; skip style"). Without "skip style", reviewers invent work.

## Steering
- Watch the first minute. Esc the moment it drifts.
- After two failed corrections: `/clear` and one better prompt that folds in what you learned. Not a third correction.
- `/rewind` to try the bold approach and roll back.
- After a mediocre fix: "Knowing everything you know now, scrap this and implement the elegant solution."
- "Grill me on these changes and don't let me submit until I pass." Use this for interview prep.
- "Prove this works: diff behavior between the previous commit and now."

## Standing memory
- CLAUDE.md stays short: commands, misleading spots, decisions not in the repo, anything corrected twice.
- After every correction: "Add a rule to CLAUDE.md so this doesn't happen again." (Never touch the `@AGENTS.md` line.)
- A rule that must never be broken goes in a hook or deny rule, not in CAPS.
- `/clear` between unrelated tasks. `/compact keep <focus>` on long sessions.

## Enforced, not hoped
- PostToolUse hook: format on every Edit/Write.
- Stop hook: tests must pass before a turn ends (exit 2 sends it back).
- Deny rules: `.env`, secrets.
- Subagents: `spec-reviewer` and `adversary` are read-only (tools: Read, Grep, Glob), which the harness enforces.

## Codex specifics
- Prompt = goal + context (files, errors) + constraints + "done when".
- Codex reads the starter AGENTS.md automatically. Put Codex-only guidance in `.agents/skills/`, never in a rewritten AGENTS.md.
- `/review` against the base branch or uncommitted changes. `/fork` when work truly branches. One chat per coherent unit of work.
- Same mistake twice → ask for a retrospective and add a skill rule.
