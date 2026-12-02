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
