# pre-codex skill

Pre-Codex audit gate by Claude CoWork (CW), packaged as a Claude Code skill.

## What it does

Runs 8 structured checks against a PR + the project's plan maestro before the PR is elevated to Codex for formal audit. Returns 🟢/🟡/🔴 verdict with blocking items.

Eliminates the manual round-trip where CW reviews the PR before Codex.

## When it triggers

Automatic on phrases like:
- "elevar a Codex"
- "pedirle auditoría a Codex"
- "PR listo para auditoría"
- "/pre-codex"

Or manually invoked.

## Install

### Option A — per-project (recommended for now)

Copy the skill into your project's `.claude/skills/`:

```bash
cp -R pre-codex-skill /path/to/repo/.claude/skills/pre-codex
```

Confirm it loads:

```bash
cd /path/to/repo
claude --list-skills | grep pre-codex
```

### Option B — per-user (across all projects)

```bash
mkdir -p ~/.claude/skills
cp -R pre-codex-skill ~/.claude/skills/pre-codex
```

### Option C — as a plugin marketplace skill

Bundle as `.skill` (zip with `.skill` extension) and publish to your team's plugin marketplace.

## Optional — slash command

To invoke with `/pre-codex` instead of waiting for auto-trigger, add this file to `.claude/commands/pre-codex.md`:

```markdown
Run the `pre-codex` skill on the PR I'm about to elevate to Codex.

Inputs needed:
- PR URL or number
- Sub-phase of the plan this PR implements
- Authorized line budget (base + any approved deltas)

Return the filled report.
```

## Optional — bind to project workflow

Add to your project's `CLAUDE.md`:

```markdown
## Workflow obligatorio antes de elevar a Codex

Antes de pedirle auditoría a Codex sobre cualquier PR, invocar la skill
`pre-codex` (o el slash command `/pre-codex`). Si el verdict es 🟡 o 🔴,
cerrar los items antes de elevar. Solo elevar a Codex con 🟢.
```

## Structure

```
pre-codex/
├── SKILL.md           # Manifest + when to use + how to run
├── checklist.md       # The 8 checks in detail
├── templates/
│   └── report.md      # Output template
└── README.md          # This file
```

## License

Same as the parent project.

## Versioning

- v1 (2026-05-24) — initial release with the 8 checks calibrated for SOLE AI master plan.
