# Fleet task ROOT-ENV-1: root: update .env.example to the five PVDAQ sites and new historical settings

Repo: workspace root
Branch: `root-env-1-five-sites` (base: `main`)
Risk tier: docs | Turn budget: 10
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).

2. `services/ingestion-func/src/config.py` (read only: the settings and their syntax).

## What to build
Update the root `.env.example` (ingestion section) so a fresh `docker compose up` ingests the five
sites of the verified run: `PVDAQ_HISTORICAL_SITE_IDS=9068,9069,2107,2105,7333:5_min` and
`PVDAQ_HISTORICAL_EXCLUDE_FILES=7333:_dc_`, each with a one-line comment on the syntax. Change
nothing else in the file. You are acting as the Contract Owner: this file is a shared contract.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `.env.example`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `INGEST-RUN-1` must be **merged** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **contracts-check** (cwd `.`): `python scripts/check-contracts.py` -- must exit 0
- **queue-topology** (cwd `.`): `python scripts/verify-queue-topology.py` -- must exit 0

## Operational notes
- Contract Owner task (root .env.example is a shared contract, AGENTS.md section 3).

## Hard rules (non-negotiable)
- Local commits only, on `root-env-1-five-sites`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

