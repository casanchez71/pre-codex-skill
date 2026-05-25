# pre-codex — Detailed checklist (8 checks)

Each check has:
- **Goal** — what we're verifying.
- **How to gather evidence** — concrete commands or file reads.
- **Pass criteria** — what GREEN looks like.
- **Failure modes** — what triggers YELLOW vs RED.
- **Items template** — how to phrase the items the author must close.

---

## Check 1 — Line budget vs authorized

**Goal:** verify the PR did not exceed the line budget without the `frenar y explicar` step required by the plan.

**How to gather evidence:**
```bash
# Real lines added in the PR
gh pr view <NUMBER> --json additions,deletions
# Or: git diff main..<branch> --stat | tail -1
```
Then read the plan's budget for this sub-phase (search the plan for "Presupuesto POR PR" or similar table).

**Pass criteria (🟢):**
- Real additions ≤ authorized budget (base + any approved deltas).

**Failure modes:**
- 🟡 YELLOW: 1-15% over authorized, AND the plan's log shows a `frenar y explicar` entry with timestamp.
- 🔴 RED: any of:
  - >15% over authorized, OR
  - over authorized without a `frenar y explicar` entry in the plan log, OR
  - the PR description claims a different authorized budget than the plan actually shows.

**Items template:**
- `[Check 1 — RED] PR has X lines (added), authorized was Y (base Z + delta W approved on DATE). Excess = X-Y = N lines (P%). Required: justify each delta block (edge functions, migrations, oportunistic fixes) line-by-line in the plan's "Registro de avances" before elevating.`

---

## Check 2 — Scope creep documentation

**Goal:** every file touched outside the PR's declared scope must have a justification line in the plan or PR description.

**How to gather evidence:**
```bash
gh pr view <NUMBER> --json files | jq -r '.files[].path' | sort
```
Compare against the scope description for this sub-phase in the plan. Any file outside that scope must be justified.

**Pass criteria (🟢):**
- All files touched are within the declared scope, OR
- Files outside scope have an explicit "why included here" line in the plan log or PR description.

**Failure modes:**
- 🟡 YELLOW: 1-2 files outside scope without justification (likely oportunistic, low risk).
- 🔴 RED: 3+ files outside scope, OR any file outside scope is in a `_shared/` / core path.

**Items template:**
- `[Check 2 — YELLOW] File <PATH> touched but not declared in scope. Add line to plan log: "Included in PR X because: <reason>. Lines added: N."`

---

## Check 3 — Canonical-path violations

**Goal:** detect hacks bypassing the plan's official methods (Artefacto 7 for resolved_configs, the canonical path for migrations, the canonical channels for alerts, etc.).

**How to gather evidence:**
```bash
# Edge functions created in this PR
gh pr view <NUMBER> --json files | jq -r '.files[].path' | grep "supabase/functions/" | grep -v test
# Migrations created in this PR
gh pr view <NUMBER> --json files | jq -r '.files[].path' | grep "supabase/migrations/"
```
Read the relevant Artefacto / decision in the plan for each artifact type.

For SOLE AI specifically, watch for:
- New edge functions when the plan says "only via `agent-publish` or script Deno" → potential Artefacto 7 violation.
- SQL migrations with `jsonb_set` directly on `agent_profiles.config` or `resolved_configs.content` without going through `agent-publish`.
- Inline alert producers in the wrong layer (e.g. alert that should be a `pg_cron` job is hardcoded in the recorder, or vice versa).

**Pass criteria (🟢):**
- All artifacts follow the canonical path declared in the plan.
- Any exception has a commit message prefix `[EMERGENCIA-X]` AND a justification line in the plan.

**Failure modes:**
- 🟡 YELLOW: 1 violation that was clearly emergency, properly tagged, properly justified, and removed before merge (e.g. temporary edge function deleted post-fix).
- 🔴 RED: any violation without `[EMERGENCIA-X]` commit, or without justification in the plan, or still present in prod at merge time.

**Items template:**
- `[Check 3 — RED] Edge function <NAME> created in commit <SHA>. The plan's Artefacto 7 only permits "agent-publish" or "scripts/republish-*.ts via that flow". Required: (a) document the bloqueo de auth that forced this, (b) confirm script Deno was tried first and why it failed, (c) prefix the commit message retroactively in plan log as [EMERGENCIA-REPUBLISH], (d) confirm total deletion from prod/staging/secrets.`

---

## Check 4 — New risks undocumented

**Goal:** any R-XX reference in the PR description must be a real row in plan §9.1 (Riesgos identificados).

**How to gather evidence:**
```bash
gh pr view <NUMBER> --json body | grep -oE "R-[0-9]+"
grep -n "^| R-" docs/PLAN_MAESTRO_MOTOR_Y_FACTORY_WORLD_CLASS.md
```
Cross-reference.

**Pass criteria (🟢):**
- Every R-XX in the PR description exists in §9.1 with probability/impact/mitigación filled.

**Failure modes:**
- 🔴 RED: any R-XX in the PR description not registered in §9.1. (This is always RED because risks-not-registered become invisible.)

**Items template:**
- `[Check 4 — RED] R-20 mentioned in PR description ("10 users huérfanos") but not in §9.1. Required: add row with severity, probability, impact, mitigation, and decide if it blocks merge or is deferred.`

---

## Check 5 — Smoke coverage vs mandatory Fixes

**Goal:** every Fix H-X (or equivalent named decision) that the plan declared mandatory for this sub-phase must have a smoke test that exercises it end-to-end.

**How to gather evidence:**
- Read the plan to extract the list of mandatory Fixes for this sub-phase (search for `Fix obligatorio`, `H-1`, `H-2`, etc.).
- Read the PR description to extract the smoke tests executed.
- Cross-reference: each Fix → which smoke test exercises it.

**Pass criteria (🟢):**
- Every mandatory Fix has at least one smoke test that exercises it.
- The smoke test is concrete (run ID, command, expected output), not abstract.

**Failure modes:**
- 🟡 YELLOW: 1 Fix without specific smoke, but the author committed in writing to verify it in the next PR.
- 🔴 RED: Fix declared mandatory has no smoke AND no deferred-with-owner commitment.

**Items template:**
- `[Check 5 — YELLOW] Fix H-3 (project_output_read in downstream agents) has no smoke test. The Buscador smoke does not exercise this. Add: (a) dummy run of curador-contexto reading via project_output_read from an upstream output, OR (b) explicit risk-open entry in plan with owner/date for verification in PR2.`

---

## Check 6 — Test delta for new signals

**Goal:** if the PR introduces new runtime signals (tokens, cost, model_used, status_detail, new alert types), there must be new tests, not just modified tests.

**How to gather evidence:**
```bash
gh pr view <NUMBER> --json files | jq -r '.files[].path' | grep -E "test|spec"
# For each test file, check if it's new (added) or modified
gh pr view <NUMBER> --json files | jq -r '.files[] | select(.path|test("test|spec")) | "\(.additions) \(.deletions) \(.path)"'
```
A new test file has `deletions: 0` and `additions: N`. A modified test has both > 0.

**Pass criteria (🟢):**
- For each new signal documented in the PR description, at least one new test (or new test block in existing file) explicitly asserts on that signal.

**Failure modes:**
- 🟡 YELLOW: signals have only assertions in modified existing tests, no new tests.
- 🔴 RED: signals have no test coverage at all.

**Items template:**
- `[Check 6 — YELLOW] PR introduces tokens_total, cost_usd, model_used persistence. Modified tests in recorder-payload.test.ts cover these. No new test file. Acceptable but recommend adding a new test file specifically for the OpenAI adapter's usage extraction to lock the contract.`

---

## Check 7 — Plan log updated

**Goal:** the `Registro de avances` section of the plan maestro must have an entry for this PR with commit, files, time real, decisions, blockers.

**How to gather evidence:**
```bash
grep -A 1 "<PR_NUMBER>\|<branch_name>\|<commit_sha_short>" docs/PLAN_MAESTRO_MOTOR_Y_FACTORY_WORLD_CLASS.md
```
Verify a row exists with all required columns.

**Pass criteria (🟢):**
- Row exists with: date, sub-phase, IA pura estimated, calendar estimated, IA pura real, calendar real, status, PR link, notes (covering decisions/blockers/deviations).

**Failure modes:**
- 🟡 YELLOW: row exists but is incomplete (missing 1-2 columns).
- 🔴 RED: no row, OR row exists but says "pendiente" while the PR is actually open.

**Items template:**
- `[Check 7 — RED] No row in §Registro de avances for PR #362. Required: add row with: PR link, commits (one line per significant commit), time IA real vs estimated, line count real vs budget, scope deviations, blockers encountered.`

---

## Check 8 — PR description coherence

**Goal:** the "Antes/Después" or "Lo que cambió" table in the PR description must match what the diff actually changes.

**How to gather evidence:**
```bash
gh pr view <NUMBER> --json body
gh pr diff <NUMBER>
```
For each row in the "Antes/Después" table:
- "Antes" claim: verify the pre-state was actually true (search git history or current main).
- "Después" claim: verify the diff actually implements it.

**Pass criteria (🟢):**
- Every claim in the table is verifiable in the diff or the linked smoke test output.

**Failure modes:**
- 🟡 YELLOW: 1 claim is fuzzy or unverifiable but harmless.
- 🔴 RED: any claim is false (the "Después" state is not what the diff produces), OR any claim references a smoke test output that cannot be reproduced.

**Items template:**
- `[Check 8 — RED] PR description says "9/9 con flag ON" but only 8 of the 9 republish migrations include feature_flags_snapshot.worker_tools_enabled=true. Migration for <SLUG> is missing the flag. Either add it or correct the claim to "8/9".`

---

## Final verdict computation

| Result | Action |
|---|---|
| All 8 🟢 | ELEVATE TO CODEX |
| 1-2 🟡, no 🔴 | Close items, re-run skill, then elevate |
| Any 🔴 | DO NOT ELEVATE. Close blocking items, re-run skill. |
| 3+ 🟡 | Treat as 🔴 (too many unknowns to elevate). |

When returning the report, always include in the header:
```
✅ Checks 🟢: N
🟡 Checks 🟡: N (items to close)
🔴 Checks 🔴: N (BLOCKING items to close)

Verdict: 🟢 ELEVATE / 🟡 FIX ITEMS THEN ELEVATE / 🔴 DO NOT ELEVATE
```
