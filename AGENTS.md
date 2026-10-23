# Rules for agents working on this repo

- The skill lives in `skills/review-repair/`, the read-only reviewer agent in `skills/review-repair/agents/rr-reviewer.md`.
  On the owner's machine `~/.claude/skills/review-repair` and `~/.claude/agents/rr-reviewer.md` link here, so edits are live at once.
  It is linked from `~/.claude`, not `~/.agents/skills`, because Codex has its own `review-repair` skill and reads `~/.agents/skills` too.
- The skill text is in Czech. Keep it plain and short.
- The skill reads the strongest model from the jev skill's `models.json` (top tier `claude.model` and `claude.fallback`). Keep that lookup working when jev is not installed.
- Other people use this skill. Keep changes small; a review must never start fixing without the owner's choice (`fix=ask`) unless they passed `fix=yes`.
- Every change that alters behaviour gets a line under `## Unreleased` in `skills/review-repair/CHANGELOG.md`, in the same commit.
- Release only when the owner asks, with the `release` skill (`.claude/skills/release/`). It holds the version rules and runs the checks.
- Commit messages: subject and short body only, no Co-Authored-By or AI attribution.
