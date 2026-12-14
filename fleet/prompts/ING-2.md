# Fleet task ING-2: ingestion-func: replay dataset-available events from bronze, skipping duplicate versions

Repo: services/ingestion-func (Python 3.11, Azure Functions v4)
Branch: `ing-2-replay-from-bronze` (base: `main`)
Risk tier: code | Turn budget: 40
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. `services/ingestion-func/CLAUDE.md` (this repo's own commands).
3. `.specify/memory/platform-constitution.md` and `.specify/memory/constitution.md` (VI: a reconciliation sweep must be able to emit events for bronze objects whose event was never emitted).
4. `src/cloudevents_envelope.py` (`build_dataset_envelope`, `_deterministic_event_id`), `src/service_bus_emitter.py`, `src/adls_store.py`, `src/file_tracking_store.py`, and the emit step in `historical_worker` (`function_app.py`).
5. `docs/runs/2026-12-pvdaq-full-ingest.md`: 29 files (all of 9068 and 2105) have no event; 5 `_v2` duplicates in 9068.

## What to build
A command that re-emits `solar.pvdaq.dataset.available.v1` for datasets already in bronze, without
touching bronze. It is how processing gets fed: the Service Bus emulator does not retain messages.

1. **`src/replay.py`** (logic, testable without I/O) and **`scripts/replay_from_bronze.py`** (CLI).
   CLI: `--site <id>` (repeatable), `--all`, `--dry-run` (default **on**; `--emit` to send),
   `--limit N`, `--output <path.json>` for a machine-readable report. It uses the same config loader
   and the same `ServiceBusEmitter` as the worker, so local/cloud switching behaves identically.
2. **Source of truth: establish it before coding.** Bronze CSVs carry `s3_key` in blob metadata; the
   tracking table has completed versions with `file_hash`; the `metadata.json` sidecar is **one per
   dataset per ingestion date** and a same-day rerun overwrites it, so it cannot describe both `_v1`
   and `_v2`. Build each event from the blob + tracking entity; use the sidecar only as a
   cross-check. Write the chosen rule in the module docstring.
3. **Envelope:** built with `build_dataset_envelope`, so it is validated against the vendored
   contract. The CloudEvent `id` is `_deterministic_event_id(s3_key, version)`: identical to the
   original event, so a consumer deduplicating on `id` (processing R3.10) treats a replay of an
   already-delivered event as a no-op. Use a **new** `correlation_id` per replay run, and a real
   `traceparent` from the current span.
4. **Duplicate versions:** for each `s3_key`, emit only the earliest version of each distinct
   `file_hash`. Later versions with the same hash are reported as `skipped_duplicate_version`.
5. **Report** (stdout summary + `--output` JSON): per site — bronze objects, would-emit/emitted,
   skipped duplicates, errors with the file name. Exit non-zero if any object could not be resolved
   or any emit failed.
6. **Out of scope:** writing to bronze; changing the worker; deciding which events "were never
   sent" (no reliable record exists; replay of everything is safe because `id` is deterministic).

**Tests:** dry-run emits nothing; `_v1`/`_v2` with equal hashes → one event for v1, v2 reported as
skipped; differing hashes → two events; envelope validates against the vendored contract and `id`
equals the original worker's id for the same `(s3_key, version)`; `--site` filters; an emit failure
gives a non-zero exit and is in the report.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `src/replay.py`
- `scripts/replay_from_bronze.py`
- `tests/unit/test_replay.py`
- `tests/integration/test_replay.py`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `INGEST-RUN-1` must be **merged** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **ruff** (cwd `.`): `ruff check .` -- must exit 0
- **format** (cwd `.`): `ruff format --check .` -- must exit 0
- **unit-tests** (cwd `.`): `pytest tests/unit` -- must exit 0

## Operational notes
- Never writes to bronze. Emits only.
- Runs in parallel with ING-1 and ING-3: disjoint paths.

## Hard rules (non-negotiable)
- Local commits only, on `ing-2-replay-from-bronze`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

