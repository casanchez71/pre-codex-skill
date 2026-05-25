---
name: pre-codex
description: Pre-Codex audit gate by Claude CoWork (CW). Use BEFORE elevating any PR to Codex for formal audit. Catches budget overruns, scope creep, canonical-path violations, undocumented risks, missing smoke coverage, and plan/log drift — the recurring failure patterns of the SOLE AI master plan. Triggers automatically on phrases like "elevar a Codex", "pedirle auditoría a Codex", "Codex auditá", "audit PR", "PR ready for review", and any pre-merge handoff to external audit. Returns a structured 🟢/🟡/🔴 report with blocking items. If 🟡 or 🔴, the PR must NOT be elevated until the items are closed.
---

# pre-codex — Pre-Codex audit by Claude CoWork

## When to use

Whenever Claude Code is about to elevate a PR (or a `.md` update) to Codex for formal audit. This skill runs the **same 8 checks** that CW would run manually on any PR before audit, eliminating one round-trip of human review.

**Trigger phrases (any of these in user or AI message):**
- "elevar a Codex" / "pedirle auditoría a Codex" / "Codex auditá"
- "PR listo para auditoría" / "PR ready for review"
- "pre-Codex" / "antes de Codex"
- "/pre-codex" (slash command)

**Do NOT use:**
- For incremental commits within the same PR
- For documentation-only changes that don't affect a PR
- After Codex has already given 🟢 (this is pre-audit, not post-audit)

## What the skill does

Runs 8 structured checks against the PR + the project plan maestro (`docs/PLAN_MAESTRO_MOTOR_Y_FACTORY_WORLD_CLASS.md`) and returns a report. Each check has a binary outcome and, if failing, a specific list of items the PR author must close before elevating.

## Required inputs

Before running, gather:
1. **PR URL or PR number** (e.g. `#362` or `https://github.com/.../pull/362`).
2. **PR scope claim** — what sub-phase of the plan this PR supposedly implements (e.g. "C bis.1 Motor signals").
3. **Authorized line budget** — the budget from the plan maestro, plus any explicit deltas Carlos approved during the PR (e.g. "700 base + 5% authorized = 735").
4. **The plan maestro file path** — usually `docs/PLAN_MAESTRO_MOTOR_Y_FACTORY_WORLD_CLASS.md`.

If any input is missing, ASK before running the checks. Do not invent.

## How to run

1. Read `checklist.md` from this skill directory to get the 8 checks in detail.
2. For each check, gather evidence (run `gh pr diff`, `git diff`, `wc -l`, `grep` over the plan, etc.).
3. Fill in the report template at `templates/report.md` with one section per check.
4. Compute the overall verdict:
   - 🟢 **GREEN** — all 8 checks pass. Elevate to Codex.
   - 🟡 **YELLOW** — 1-2 checks have minor items. Close them, then elevate.
   - 🔴 **RED** — 3+ checks fail OR any check has a "blocker" item. Do NOT elevate.
5. Return the filled report inline.

## The 8 checks (summary — full detail in `checklist.md`)

| # | Check | What it catches |
|---|---|---|
| 1 | Line budget vs authorized | PR exceeds budget without prior `frenar y explicar` step |
| 2 | Scope creep documentation | Files touched outside the PR's declared scope without justification |
| 3 | Canonical-path violations | Edge functions / SQL migrations / hacks bypassing the plan's official methods (Artefacto 7 etc.) |
| 4 | New risks undocumented | R-XX references in the PR description not registered in plan §9.1 |
| 5 | Smoke coverage vs mandatory fixes | Each Fix H-X declared mandatory must have a smoke test that exercises it |
| 6 | Test delta for new signals | New runtime signals (tokens, cost, etc.) must have new tests, not only modified ones |
| 7 | Plan log updated | The `Registro de avances` section reflects this PR's commits, time, decisions, blockers |
| 8 | PR description coherence | "Antes/Después" claims in PR description match what the diff actually changes |

## Output contract

The skill must return the filled `templates/report.md` with:
- Header: PR number, scope claim, date, line counts (real / authorized / delta %)
- One section per check with 🟢/🟡/🔴 and the items
- Final verdict with explicit "ELEVATE TO CODEX" or "DO NOT ELEVATE — fix items below first"
- If 🟡 or 🔴: numbered list of items the author must close, in order of priority

## Rules of engagement

- **Cite, don't paraphrase.** Each finding must cite the file + line / commit / migration where it was detected.
- **No inventing defaults.** If a check needs data not provided, ask the user. Don't assume.
- **No softening.** If a check is RED, say RED. Do not downgrade to YELLOW to be polite.
- **Anti-cáscara clause.** If a section of the plan says "después vemos" or "definir", treat it as RED for any PR that depends on that decision being closed.
- **Preserve the chain.** This skill does NOT replace Codex. It catches errors cheaply before they reach Codex's queue. Codex remains the final auditor.

## Examples

### Example 1 — minimal invocation
User: "CC, antes de elevar PR #362 a Codex corré la skill pre-codex."

The skill:
1. Reads PR #362 (via `gh pr view 362 --json files,additions,deletions,body`).
2. Reads `docs/PLAN_MAESTRO_MOTOR_Y_FACTORY_WORLD_CLASS.md` to find the budget for C bis.1.
3. Runs the 8 checks.
4. Returns the report.

### Example 2 — with explicit deltas
User: "Hago pre-codex sobre PR #380. Carlos aprobó +10% sobre el presupuesto."

The skill respects the +10% authorized delta when computing check #1.

### Example 3 — missing inputs
User: "Corré pre-codex."

The skill asks: "¿Sobre qué PR? ¿Y cuál es el presupuesto autorizado del plan?"
