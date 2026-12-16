# Fleet task ROOT-Q-1: root: SERVICEBUS_VALIDATED_QUEUE_NAME and spec 003 settings in .env.example and docker-compose.yml

Repo: workspace root
Branch: `root-q-1-validated-queue-settings` (base: `main`)
Risk tier: ci | Turn budget: 15
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. In `services/processing-func` (read only): `src/DatasetProcessingFunction/local.settings.json.template` and `specs/003-silver-quarantine-quality/` (`quickstart.md`, the hand-off note if present).
3. `docker-compose.yml`, `.env.example`, `servicebus-emulator/config.json`.

## What to build
Make the root stack match processing-func after spec 003 US6/US7:
- Rename `SERVICEBUS_BRONZE_QUEUE_NAME` to `SERVICEBUS_VALIDATED_QUEUE_NAME` (value stays `dataset-validated`) in `.env.example` and in every place `docker-compose.yml` passes it.
- Add, with a one-line comment each and the spec defaults: `FUTURE_TIMESTAMP_TOLERANCE_MINUTES=0`, `SOURCE_CLAIM_LEASE_SECONDS=300`, `SOURCE_BUSY_RETRY_DELAY_SECONDS=30`, `SOURCE_BUSY_MAX_RESCHEDULES=10`, and pass them to the processing service in `docker-compose.yml`.
- Confirm `storage-init` still creates `bronze`, `silver`, `quarantine` and `schema-registry` (no change expected).
- Do not change queue names or `maxDeliveryCount` in `servicebus-emulator/config.json`. You are acting as the Contract Owner.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `.env.example`
- `docker-compose.yml`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `P003-US6` must be **pushed** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **contracts-check** (cwd `.`): `python scripts/check-contracts.py` -- must exit 0
- **queue-topology** (cwd `.`): `python scripts/verify-queue-topology.py` -- must exit 0

## Operational notes
- Contract Owner task. Merge only after P003-US6 is merged, in the same root PR as the processing-func pointer bump.

## Hard rules (non-negotiable)
- Local commits only, on `root-q-1-validated-queue-settings`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

