# review-repair skill

A Claude Code skill that reviews finished Git changes in a fresh context and then fixes
the confirmed bugs. The main agent only orchestrates and verifies:

1. It pins the changes (uncommitted by default) and starts several independent,
   read-only reviewers in parallel, each with a different focus.
2. It checks every finding against the code itself and drops what does not hold.
3. It shows the confirmed findings and asks once which ones to fix.
4. Fixers (models picked by [jev](https://github.com/danekkalivoda/jev-skill)) make minimal
   fixes, each owning its own files. A fresh reviewer checks every fix wave, at most 3 waves.

Nothing is staged, committed or pushed.

## Install

```sh
npx skills add danekkalivoda/review-repair-skill
```

Also install the reviewer agent, which has no write tools:

```sh
mkdir -p ~/.claude/agents
curl -fsSL https://raw.githubusercontent.com/danekkalivoda/review-repair-skill/main/skills/review-repair/agents/rr-reviewer.md -o ~/.claude/agents/rr-reviewer.md
```

Without it the skill falls back to `general-purpose` reviewers with read-only instructions.

## Update

```sh
npx skills update
```

## Use

```text
/review-repair
/review-repair staged
/review-repair since main reviewers=5
/review-repair fix=yes
```

| Parameter | Default | Meaning |
| --- | --- | --- |
| `scope` | `uncommitted` | `uncommitted`, `unstaged`, `staged`, commits, `A..B`, `since <ref>`, a time range |
| `reviewers` | `3` | Number of independent reviewers |
| `fix` | `ask` | `ask` after the review, `yes` fixes without asking, `no` only reports |
| `rounds` | `3` | Most fix waves, each followed by a review |

Reviewers use the strongest Claude model in jev's `models.json` (top tier, with its fallback when the
subscription lacks it). Without jev they use `opus`.
