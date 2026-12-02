# FAILURE-MODES.md

Disposition: **ABORT** (would write silently wrong output) · **DEGRADE** (named, counted state; row still valid) · **FAIL ROW** (escalation row, run continues)

| # | Failure | Detection | Disposition | Test |
|---|---|---|---|---|
| F1 | API timeout / 5xx | exception | retry 1× → FAIL ROW (escalation) | test_api_failure_escalates |
| F2 | Schema-invalid model output | validator | retry 1× → FAIL ROW | test_schema_violation |
| F3 | Prompt injection in untrusted field | fence + flag | DEGRADE (flag, rules ignore text) | test_injection_isolation |
| F4 | Budget exhausted | cost tracker | stop new calls; cached rows replay; remaining → FAIL ROW | test_budget_stop |
| F5 | Output schema mismatch at write | full-file validate | ABORT (no file written, exit 3) | test_no_partial_write |
| F6 | Mislabeled file type | magic bytes | DEGRADE | test_magic_bytes |
| F7 | Model cites resource/evidence it never received | gate seen-set check | reject → diff → max 3 → engine fallback (DEGRADE, counted) | test_unseen_resource_rejected |
| F8 | 3 consecutive provider errors | circuit breaker | stop calls; remaining rows engine/escalation | test_circuit_opens |
| F9 | Unresolved identity + destructive step | engine/gate check | ABORT row (raise) | test_unresolved_identity_no_remediation |
| F10 | Model classification ≠ deterministic guard | intake comparison | guard wins, logged (DEGRADE) | test_guard_wins |
