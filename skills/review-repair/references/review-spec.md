GOAL
Independent read-only correctness review of a diff. Find real bugs the change adds or makes worse.

CONTEXT
- Repo: {REPO}
- Diff to review: `{DIFF_CMD}` (read surrounding code and callers as needed).
- Intent (ticket, user prompt, or PR/MR description): {INTENT}
- Focus / risk areas: {RISK_AREAS}
- Rejected findings (do not re-open): {REJECTED}

WHAT TO CHECK
- Functional correctness, edge cases, state transitions, null/empty/legacy values, error handling.
- Contracts, API/DB/UI integration, permissions and security, data consistency, concurrency and double-submit.
- Regressions in callers outside the diff: search callers of changed functions, return shapes, or fields.

DONE WHEN
Every finding is traced through the actual code with cited `file:line`, and false alarms are dropped.

DO NOT
- Do not edit files or run git writes (no add, checkout, stash, commit, push). Do not invoke `/code-review` or `conformance-review`.
- Do not report style preferences, speculative cleanups, or pre-existing issues outside the changes. Do not rerun the full test suite.

RETURN
Write the report to `{REPORT_PATH}` (or return it inline if no path was given). Ranked most severe first. Per finding:
- `file:line`
- severity (`P0`–`P3`, or `important` / `nit`)
- one-sentence defect
- concrete failure scenario (inputs/state -> wrong result) and code evidence
- minimal suggested fix in one line
- confidence (`high` / `medium`)

Put unverified hypotheses and blocked checks in a separate section. List what you read and any read-only checks you ran. If nothing important is found, say "žádné nálezy" and list what you covered.
