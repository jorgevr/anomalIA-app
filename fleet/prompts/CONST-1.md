# Fleet task CONST-1: root: add platform-constitution drift check to check-contracts.py and CI

Repo: workspace root
Branch: `const-1-constitution-drift-check` (base: `main`)
Risk tier: ci | Turn budget: 20
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).

2. `docs/platform-constitution.md` §7 and §11 (why it is vendored) and ADR 0004 rule 4 (why
   drift is checked only at the workspace root).
3. `scripts/check-contracts.py`, `check_vendoring` (the pattern to follow).

## What to build
`docs/platform-constitution.md` is the authoritative copy of the platform constitution. Each
service carries a byte-identical copy at `services/<service>/.specify/memory/platform-constitution.md`.
Nothing detects drift between them today. Add that check:

1. In `scripts/check-contracts.py`, add a check (e.g. `check_governance_vendoring`) called from
   `main()` that, for **each** service in the existing services list (reuse what
   `contracts/vendoring.json` / `SERVICES` already give you; do not hard-code a third list),
   compares `docs/platform-constitution.md` with the service copy byte for byte and reports via
   the existing `Report`, check name `governance`. Reuse `submodule_checked_out` and
   `first_difference`.
   - Submodule not checked out -> FAIL (never a vacuous pass).
   - Service copy missing -> FAIL.
   - Root file missing -> FAIL.
   - Bytes differ -> FAIL with the first difference. CRLF vs LF counts as drift.
2. Do NOT add the constitution to `contracts/vendoring.json`: that manifest is for files under
   `contracts/` and is consumed with that assumption. Keep the governance list as one constant
   in the script.
3. Add `scripts/tests/test_governance_vendoring.py` (pytest) covering: identical copies pass;
   one changed byte fails; a missing copy fails; an unchecked-out submodule fails; a CRLF/LF-only
   difference fails. Use `tmp_path` and monkeypatch the module's path constants; never modify the
   real repo files in a test.
4. In `.github/workflows/contracts.yml`, rename the drift step so its name covers governance docs
   too, and add `pytest` to the installed packages plus a step `python -m pytest scripts/tests -q`.
   The workflow already runs on every PR, so no path filters are needed.
5. Keep the existing behaviour and output format of every other check unchanged.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `scripts/check-contracts.py`
- `scripts/tests/**`
- `.github/workflows/contracts.yml`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `CONST-0` must be **merged** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **contracts-check** (cwd `.`): `python scripts/check-contracts.py` -- must exit 0
- **drift-tests** (cwd `.`): `python -m pytest scripts/tests -q` -- must exit 0
- **fleet-validate** (cwd `.`): `python tools/fleet/fleet.py validate` -- must exit 0

## Operational notes
- Contract Owner task. Do not edit docs/platform-constitution.md or the vendored copies; only detect drift.
- Must not run concurrently with any other task touching scripts/check-contracts.py.

## Hard rules (non-negotiable)
- Local commits only, on `const-1-constitution-drift-check`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for every fleet task, with exactly one escape hatch: a file named verbatim (not by glob) in that task's own `allowed_paths`. This task's `allowed_paths` names `.github/workflows/contracts.yml` verbatim, so that exact file -- and only that file -- may be touched; every other path under `.github/workflows/` stays off-limits.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.
