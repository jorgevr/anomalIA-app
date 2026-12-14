# Fleet task ING-3: ingestion-func: fix Dockerfile build and update .env.example to the five sites

Repo: services/ingestion-func (Python 3.11, Azure Functions v4)
Branch: `ing-3-docker-env` (base: `main`)
Risk tier: ci | Turn budget: 25
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. `services/ingestion-func/CLAUDE.md` (this repo's own commands).
3. `docs/runs/2026-12-pvdaq-full-ingest.md` (open items: the Dockerfile is broken, `.env.example` lists old sites).
4. `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `.env.example`, `src/config.py` (the settings and their syntax).

## What to build
1. **Reproduce first.** Run `docker build -t ingestion-func:ing-3 .` from a clean tree and record the
   exact failure in your final message. Then fix the root cause in `Dockerfile` / `.dockerignore`.
   Checks to make: everything the app imports at runtime is copied into the image (`src/`,
   `schemas/` including the vendored `schemas/contracts/`, `host.json`), nothing from `specs/`,
   `docs/`, `.venv/` or tests is needed at runtime (AGENTS.md: anything read at runtime is inside the
   image), and the build stage and runtime stage use the same Python.
2. **`.env.example`:** `PVDAQ_HISTORICAL_SITE_IDS=9068,9069,2107,2105,7333:5_min` and
   `PVDAQ_HISTORICAL_EXCLUDE_FILES=7333:_dc_`, each with a one-line comment explaining the
   `<id>:<variant>` and `<id>:<substring>` syntax. Remove settings `src/config.py` no longer reads,
   and only those.
3. **README:** one short section on the two settings and on building the image.
4. **Out of scope:** application code; the root `.env.example` (ROOT-ENV-1); starting the compose
   stack (only one stack may run on this machine).

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `Dockerfile`
- `.dockerignore`
- `.env.example`
- `docker-compose.yml`
- `README.md`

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
- **docker-build** (cwd `.`): `docker build -t ingestion-func:ing-3 .` -- must exit 0

## Operational notes
- Only one compose stack may run on this machine (AGENTS.md section 6). docker build is fine; do not start a second stack.

## Hard rules (non-negotiable)
- Local commits only, on `ing-3-docker-env`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

