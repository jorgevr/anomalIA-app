# Fleet task ING-1: ingestion-func: duplicate guard (worker size/ETag check, dispatcher in-flight state)

Repo: services/ingestion-func (Python 3.11, Azure Functions v4)
Branch: `ing-1-duplicate-guard` (base: `main`)
Risk tier: code | Turn budget: 40
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. `services/ingestion-func/CLAUDE.md` (this repo's own commands).
3. `.specify/memory/platform-constitution.md` and `.specify/memory/constitution.md` (principle VI Idempotency, VIII Bronze).
4. `src/file_tracking_store.py` (`get_unprocessed_files`, `get_versions`, `mark_queued`, `mark_processing`, `mark_completed`), `src/adls_store.py`, and `historical_dispatcher` / `historical_worker` in `function_app.py`.
5. `docs/runs/2026-12-pvdaq-full-ingest.md`, the `_v2` section: the incident this task fixes.

## What to build
**The incident.** A second dispatcher run, started while files from the first run were still
`queued`/`processing`, re-enqueued them. `get_unprocessed_files` only treats `completed` as done, and
the worker resolved the next version and wrote a byte-identical `_v2` (5 files for site 9068).
Constitution VI says the idempotency key is source identity **plus content**; today it is status only.

1. **Worker guard (the real fix, must hold even if the dispatcher misbehaves).** Before downloading,
   take the S3 listing's size and ETag for this `s3_key` (from the work item, or a HEAD request if the
   work item does not carry them) and compare with the latest completed version of this `s3_key`.
   If both match: do not download, do not write bronze, do not emit an event; mark the file
   completed (pointing at the existing version) and log `duplicate_skipped` with `s3_key`, version and
   `correlation_id`. Record the source ETag on every new bronze version (blob metadata and/or the
   tracking entity) so future comparisons have it. For versions written before this change (no ETag
   stored), fall back to size + `file_hash` from the tracking entity after download: if the SHA-256
   equals the previous version's, log `duplicate_after_download` at WARNING and emit nothing.
   Never delete or overwrite bronze.
2. **Dispatcher in-flight state.** Do not re-enqueue a file whose latest status is `queued` or
   `processing` unless its last update is older than `PVDAQ_HISTORICAL_STALE_AFTER_MINUTES`
   (default 60; integer ≥ 1; validated at host startup in `src/config.py`). A stale re-enqueue logs
   the file, the old status and its age. Add the setting to `local.settings.json.template`.
3. **Out of scope:** `extract_category` and bronze path construction (frozen, R2.7); the replay tool
   (ING-2); the existing `_v2` blobs; `.env.example` (ING-3).

**Tests (unit, plus one integration test against Azurite if the suite has the fixture):**
- two dispatcher runs back to back while files are still `queued` → each file enqueued once;
- a `processing` entry older than the stale limit → re-enqueued, younger → not;
- worker given a work item whose size+ETag match the latest version → no download, no bronze write,
  no event, file completed;
- changed ETag → a new version is written (this is the legitimate `_v2`);
- legacy version without stored ETag, identical bytes → `duplicate_after_download`, no event;
- config: `PVDAQ_HISTORICAL_STALE_AFTER_MINUTES` invalid → startup error; with only local settings
  and with only cloud settings (AGENTS.md definition of done).

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `function_app.py`
- `src/file_tracking_store.py`
- `src/adls_store.py`
- `src/config.py`
- `local.settings.json.template`
- `tests/unit/test_file_tracking_store.py`
- `tests/unit/test_config.py`
- `tests/unit/test_adls_store.py`
- `tests/unit/test_duplicate_guard.py`
- `tests/integration/test_duplicate_guard.py`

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
- Do not touch extract_category or bronze path construction (frozen, R2.7).
- Runs in parallel with ING-2 and ING-3: disjoint paths.

## Hard rules (non-negotiable)
- Local commits only, on `ing-1-duplicate-guard`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

