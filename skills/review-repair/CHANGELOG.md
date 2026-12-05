# Changelog

All notable changes to the review-repair skill. Newest first.

## Unreleased

## 1.0.0

- Support optional `~/.config/review-repair/local.md` for machine-specific reviewers and rules, falling back to `rr-reviewer` when a configured reviewer is unavailable.
- Default reviewer mix adds built-in `/code-review` and `conformance-review` (when installed), with conformance findings verified in a separate Standards & Spec group.
- Added a generic `references/review-spec.md` template for external read-only reviewers.
- First version for Claude Code, ported from the Codex `review-repair` skill.
- The review starts right away; the only question comes after the review: which confirmed findings to fix.
- Reviewers run as the read-only `rr-reviewer` agent on the strongest model from the jev tier table (`claude.model` plus `claude.fallback`), `opus` when jev is missing.
- Fixers are routed through jev; fix rounds go back to the same fixer. A fresh reviewer checks every fix wave, at most 3 waves.
- "Clean" holds only for the pinned state, empty reviewer output is not clean, and rejected findings are not raised again.

