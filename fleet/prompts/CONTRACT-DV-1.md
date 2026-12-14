# Fleet task CONTRACT-DV-1: root: add optional data.quality_ref to dataset-validated.v1 (decision D3)

Repo: workspace root
Branch: `contract-dv-1-quality-ref` (base: `main`)
Risk tier: docs | Turn budget: 20
(stop and report if you will not finish within the turn budget -- do not keep going past it)

## Read first
1. `AGENTS.md` (workspace root).

2. `docs/adr/0002-event-naming-and-versioning.md` (rule 2: additive `data` field = minor version, no new type).
3. `contracts/dataset-validated.v1.json`, its examples, `contracts/README.md`, `docs/contracts.md` §2.2.
4. `docs/layer2-processing-spec.md` FR-11, FR-13 and decision D3.

## What to build
Add an **optional** `data.quality_ref` to `contracts/dataset-validated.v1.json`: a string, the
absolute blob URI (same pattern as `silver_path`) of the quality record processing writes for this
dataset version. Optional because existing producers do not send it yet, and `data` is already open.
Do **not** add it to `required`; do not change the type string.

- Examples: add `valid-with-quality-ref.json` and `invalid-quality-ref-not-uri.json` under
  `contracts/examples/dataset-validated.v1/`, keeping the repo's minimum counts of valid/invalid examples.
- `docs/contracts.md` §2.2: record the field, that it is a minor, additive change under ADR 0002, and
  that decision D3 of the Layer 2 brief is the reason.
- **Expected:** after this change the vendoring check reports drift for processing-func's copy.
  That is fixed by task VENDOR-DV-1; your acceptance command ignores vendoring rows only. Do not edit
  anything under `services/`.

## What you may touch
Only these paths, as globs relative to this repo's root -- nothing else, no matter
how related it looks:
- `contracts/dataset-validated.v1.json`
- `contracts/examples/dataset-validated.v1/*`
- `docs/contracts.md`

Touching anything outside this list gets this task marked `rejected` even if every
check below passes.

## Dependencies
- `CONST-0` must be **merged** before you rely on it. If it is not, stop and report -- do not try to work around it.

## Definition of done
Run every one of these yourself, in this exact cwd, before you stop -- the
orchestrator reruns them independently afterward and does not take your word for it:
- **contracts-except-vendoring** (cwd `.`): `python -c "import subprocess,sys;out=subprocess.run([sys.executable,'scripts/check-contracts.py'],capture_output=True,text=True).stdout;print(out);bad=[l for l in out.splitlines() if ' FAIL ' in l and not l.startswith('vendoring')];sys.exit(1 if bad else 0)"` -- must exit 0
- **fleet-validate** (cwd `.`): `python tools/fleet/fleet.py validate` -- must exit 0

## Operational notes
- Vendoring drift into processing-func is EXPECTED after this task and is fixed by VENDOR-DV-1. Merge order: VENDOR-DV-1 PR first, then this root PR together with the processing-func pointer bump.

## Hard rules (non-negotiable)
- Local commits only, on `contract-dv-1-quality-ref`. Never push, never open a PR, never touch `main`.
- `.claude/**`, `.mcp.json`, `.agents/**`, `.codex/**` are hard-denied for every fleet task, regardless of what `allowed_paths`
  says -- never touch them, no exceptions.
- `.github/workflows/**` is hard-denied for this task -- its `allowed_paths` does not name any workflow file verbatim, so nothing under `.github/workflows/` may be touched, no matter how related it looks.
- Never hand-edit a vendored `schemas/contracts/` copy, or anything under root `contracts/`
  directly -- that only happens via the Contract Owner role re-copying from root
  (AGENTS.md section 3).
- Never commit `.env`, `local.settings.json`, or Azurite runtime data.
- When you are completely done: stop. Do not ask questions, do not self-review, do
  not touch anything this task doesn't name.

