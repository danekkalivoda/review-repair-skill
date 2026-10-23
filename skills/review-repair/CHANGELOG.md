# Changelog

All notable changes to the review-repair skill. Newest first.

## Unreleased

- First version for Claude Code, ported from the Codex `review-repair` skill.
- The review starts right away; the only question comes after the review: which confirmed findings to fix.
- Reviewers run as the read-only `rr-reviewer` agent on the strongest model from the jev tier table (`claude.model` plus `claude.fallback`), `opus` when jev is missing.
- Fixers are routed through jev; fix rounds go back to the same fixer. A fresh reviewer checks every fix wave, at most 3 waves.
- "Clean" holds only for the pinned state, empty reviewer output is not clean, and rejected findings are not raised again.
