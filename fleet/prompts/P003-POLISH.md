# Fleet task P003-POLISH: processing-func: spec 003 Polish: metrics, spans, hand-off, docs, coverage, PR notes

Repo: services/processing-func (.NET 10 Isolated Worker)
Branch: `p003-polish-metrics-spans-hand-off-docs-cover` (base: `main`)
Risk tier: code | Turn budget: 50
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. `services/processing-func/CLAUDE.md` (this repo's own commands).
3. `.specify/memory/platform-constitution.md` and `.specify/memory/constitution.md` (both binding; the platform one wins on conflict).
4. `specs/003-silver-quarantine-quality/spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/` and `quickstart.md`. They are binding and **frozen**: do not edit them.
5. `specs/003-silver-quarantine-quality/tasks.md`: the phases and the "Dependencies and execution order" section.

## What to build
Implement exactly these tasks of `specs/003-silver-quarantine-quality/tasks.md`, test-first (Principle VII: each test task's tests must fail before its implementation task):

T078, T079, T080, T081, T082, T083, T084

- Do **only** these tasks. A task listed elsewhere in tasks.md is out of scope even if it looks small.
- Tick each task's checkbox (`- [x]`) in `specs/003-silver-quarantine-quality/tasks.md` when its tests pass. That is the only edit allowed to any file under `specs/`.
- If a task is impossible as written, or contradicts the spec, the constitution or an ADR: **stop and report it**. Do not reinterpret it, and do not change the spec to fit the code.
- Commit per task or per small group, Conventional Commits, each message ending with the task IDs.
- In your final message: the task IDs completed, the gate results, and any deviation with its reason.

T080 writes the hand-off note for other owners; it does not edit files outside this repo. **T093 (manual emulator verification) is not part of this task**: the owner runs it by hand after this PR is merged.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `scripts/verify-queue-topology.py`
- `specs/003-silver-quarantine-quality/handoff.md`
- `specs/003-silver-quarantine-quality/tasks.md`
- `src/DatasetProcessingFunction.Application/Commands/ProcessDatasetCommandHandler.cs`
- `AGENTS.md`
- `src/DatasetProcessingFunction.Application/Interfaces/IProcessingMetricsEmitter.cs`
- `src/DatasetProcessingFunction.Domain/ValueObjects/ProcessingMetrics.cs`
- `src/DatasetProcessingFunction.Infrastructure/Telemetry/ProcessingMetricsEmitter.cs`
- `tests/**`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `P003-US7B` must be **merged** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **build** (cwd `.`): `dotnet build DatasetProcessingFunction.slnx` -- must exit 0
- **format** (cwd `.`): `dotnet format DatasetProcessingFunction.slnx --verify-no-changes` -- must exit 0
- **test** (cwd `.`): `dotnet test DatasetProcessingFunction.slnx` -- must exit 0

## Operational notes
- Implements T078, T079, T080, T081, T082, T083, T084 of specs/003-silver-quarantine-quality/tasks.md.
- T080 writes the hand-off for other owners; it does not edit root files. T093 (manual emulator verification) is NOT part of this task: the owner runs it by hand.
- Run on real data only after P003-US8 is merged; never before P003-US1 with more than one file per category.

## Hard rules (non-negotiable)
- Local commits only, on `p003-polish-metrics-spans-hand-off-docs-cover`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

