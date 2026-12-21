# Fleet task ROOT-TOPO-1: root: verify-queue-topology.py reads SERVICEBUS_VALIDATED_QUEUE_NAME

Repo: workspace root
Branch: `root-topo-1-validated-queue-name` (base: `main`)
Risk tier: ci | Turn budget: 10
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. `scripts/verify-queue-topology.py`, `.env.example`, `servicebus-emulator/config.json`.

## What to build
ROOT-Q-1 renamed `SERVICEBUS_BRONZE_QUEUE_NAME` to `SERVICEBUS_VALIDATED_QUEUE_NAME` in `.env.example` and `docker-compose.yml`. `scripts/verify-queue-topology.py` still lists the old name, so it no longer treats the validated queue as a queue name read from configuration: with `.env.example` it prints `NOTE: declared in emulator but not read by either service's config: ['dataset-validated']` and still exits 0, which means the check on that queue is silently lost.
- In `scripts/verify-queue-topology.py`, replace `SERVICEBUS_BRONZE_QUEUE_NAME` with `SERVICEBUS_VALIDATED_QUEUE_NAME` in the `ENV_QUEUE_VARS` list and in the module docstring. Change nothing else in the script's behaviour.
- Verify with `.env.example` (run the script from a state where no local `.env` is used, for example by checking the printed "Env file:" line says `.env.example`; if a local `.env` exists the script reads that instead, and it is gitignored, so never edit or commit it): the "Queue names read from configuration" list must include `SERVICEBUS_VALIDATED_QUEUE_NAME = dataset-validated` and the NOTE line must be gone. Quote the relevant output lines in your final message.
- You are acting as the Contract Owner. Do not change queue names or `maxDeliveryCount` in `servicebus-emulator/config.json`.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `scripts/verify-queue-topology.py`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `ROOT-Q-1` must be **merged** (it is). If `.env.example` still contains `SERVICEBUS_BRONZE_QUEUE_NAME`, stop and report.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **contracts-check** (cwd `.`): `python scripts/check-contracts.py` -- must exit 0
- **queue-topology** (cwd `.`): `python scripts/verify-queue-topology.py` -- must exit 0

## Hard rules (non-negotiable)
- Local commits only, on `root-topo-1-validated-queue-name`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- nothing under `.github/workflows/` may be touched.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`.
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.
