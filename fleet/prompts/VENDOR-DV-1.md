# Fleet task VENDOR-DV-1: processing-func: re-vendor dataset-validated.v1.json after CONTRACT-DV-1

Repo: services/processing-func (.NET 10 Isolated Worker)
Branch: `vendor-dv-1-quality-ref` (base: `main`)
Risk tier: docs | Turn budget: 10
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).
2. `services/processing-func/CLAUDE.md` (this repo's own commands).
3. `AGENTS.md` §3: vendored contracts are re-copied byte for byte, never hand-edited.

## What to build
Copy `contracts/dataset-validated.v1.json` from the workspace repo's `contract-dv-1-quality-ref` branch
**byte for byte** to `schemas/contracts/dataset-validated.v1.json` in this repo (e.g.
`git -C <workspace> show origin/contract-dv-1-quality-ref:contracts/dataset-validated.v1.json`, written
without line-ending conversion). Verify the SHA-256 of both copies is equal and state both hashes in
your final message. No other file changes. Build and tests must still pass.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `schemas/contracts/dataset-validated.v1.json`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `CONTRACT-DV-1` must be **pushed** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **format** (cwd `.`): `dotnet format --verify-no-changes` -- must exit 0
- **build** (cwd `.`): `dotnet build` -- must exit 0
- **test** (cwd `.`): `dotnet test` -- must exit 0

## Operational notes
- Byte-for-byte copy from the CONTRACT-DV-1 branch of the workspace repo. No code changes.

## Hard rules (non-negotiable)
- Local commits only, on `vendor-dv-1-quality-ref`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

