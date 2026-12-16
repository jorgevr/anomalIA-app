# ADR 0001 — Storage layer naming: bronze / silver / quarantine

- **Status:** Accepted
- **Date:** 2026-09-24
- **Owner:** Contract Owner (`docs/agent-fleet.md` §3.4)
- **Affects:** `ingestion-func`, `processing-func`, root config

## Context

The two services currently write to **the same container with two different meanings**.

- `ingestion-func` lands a byte-for-byte source copy of each PVDAQ CSV in the container named by
  `ADLS_CONTAINER_NAME`, whose configured value is **`bronze`**
  (`services/ingestion-func/local.settings.json:31`), under
  `source=pvdaq/dataset={site_id}_{category}/ingestion_date={YYYY-MM-DD}/{dataset}_v{n}.csv`
  (`function_app.py:94-100`). The bytes are streamed and hashed but never parsed or validated
  (`src/adls_store.py:147-158`).
- `processing-func` writes **validated Parquet** to the container named by `BRONZE_FILESYSTEM`,
  default **`bronze`** (`Program.cs:152`), under `{datasetId}/{date}/data.parquet`
  (`OneLakeBronzeWriter.cs:42`).
- The local seed script puts source CSVs into `bronze` as well (`scripts/seed-azurite.js:13,69`).

So `bronze` simultaneously means "raw landing zone" and "curated output", with two incompatible path
layouts in one container. The name `raw` is configured **nowhere** — it survives only in docstrings
(`src/adls_store.py:44`, `services/ingestion-func/CLAUDE.md:10`) and in unit tests that read from
`abfss://raw@store.dfs.core.windows.net/...` (`ProcessDatasetCommandHandlerTests.cs:32`), revealing
that the original design intended `raw` = source and `bronze` = validated.

Rejected data has nowhere to go: failures dead-letter to Service Bus
(`ProcessDatasetFunction.cs:53,76,104,112,121,135,157,172`) and the rejected rows themselves are lost.

## Options

**A. `bronze` = exact source copy, `silver` = validated/canonical, `quarantine` = rejects.**
Matches the stated principle. Ingestion's container is *already* `bronze`, so every `storage_path`
the producer emits stays valid and the inbound event contract is untouched; the change is confined
to the consumer and to config.

**B. `raw` = source, `bronze` = validated.**
Matches the original design and the Fabric Lakehouse convention, but contradicts the stated principle
*and* changes every emitted `storage_path`, breaking payload values, seed scripts and all fixtures.

**C. One container, prefix-separated (`bronze/`, `silver/`).**
Cheapest config change, but forfeits container-level RBAC, lifecycle policy, retention and access
tiering — the operational reasons to split layers — and keeps the ambiguity alive inside path strings.

## Decision

**Option A.** Three containers with one meaning each:

| Container | Contents | Format | Validated | Written by |
| :--- | :--- | :--- | :--- | :--- |
| `bronze` | exact source copy, immutable, append-only versions | CSV as fetched + `metadata.json` | no | `ingestion-func` |
| `silver` | validated, canonical, typed | Parquet | yes | `processing-func` |
| `quarantine` | rejected rows (normally) or whole unparseable files, each with a reason code | rejected rows + `reason.json` | n/a | `processing-func`, `ingestion-func` |

Layer publication is signalled by **an event**, never by a directory rename — see ADR 0005, which
keeps atomic rename out of the primitives the code uses.

`silver` is partitioned by **data date, derived from the records themselves**, not by processing date.
The current implementation partitions by processing-time UTC (`OneLakeBronzeWriter.cs:42`,
`ProcessDatasetCommandHandler.cs:120`), which means a re-run or a late backfill scatters one day's
readings across several partitions and makes a date-ranged read both wrong and non-deterministic.

## Failure routing

The layer split is only meaningful if rejects have a defined destination. The rule is **the broker DLQ
is for messages, quarantine is for data** — and the two must not be conflated.

**Broker DLQ — unprocessable *messages* only.** A message goes to the dead-letter sub-queue of the queue
that delivered it when the service cannot act on the message at all:

- the envelope is invalid or fails contract validation (ADR 0004)
- the event `type` is unrecognised (ADR 0002)
- the referenced source object cannot be read (missing, unauthorised, unreachable)

These are integration faults. They are operator-actionable, carry no rows, and must be retried or fixed
upstream — never silently absorbed.

**Quarantine — rejected *data*.** When the message is valid and the source is readable, the data is the
problem, and the message is **completed, not dead-lettered**. Dead-lettering readable-but-invalid data
is the defect this rule removes: it hides a data-quality signal inside an infrastructure queue, where a
redelivery will fail identically forever.

- **Row-level (the normal case).** Invalid rows are written to `quarantine` with a reason code; valid
  rows proceed to `silver`. A partly bad file is therefore *partly* ingested, and
  `silver rows + quarantine rows = bronze source rows` always holds. No silent drops
  (`docs/agent-fleet.md` §5).
- **File-level (the exception).** Only when the file cannot be parsed at all — unreadable encoding,
  structurally broken CSV, no recoverable rows — is the whole file quarantined with a file-level reason
  code.

**`pvdaq-dead-letter` is retired.** `ingestion-func` currently routes record-level validation rejects to
a bespoke application queue (`src/service_bus_emitter.py:38-47`, `function_app.py:445,621`). That is the
same category error: rejected records are data, not undeliverable messages. **Decision:** the
`pvdaq-dead-letter` queue is removed; record-level rejects from ingestion are written to `quarantine`
under the same reason-code vocabulary, and genuinely unprocessable messages use the **broker DLQ of
their own queue** (`pvdaq-historical-work`, `raw-energy-events`). This leaves exactly one reject
destination per category across both services, rather than three mechanisms doing overlapping jobs.

## Consequences

**Positive**
- Ingestion's write path is unchanged; no emitted `storage_path` value moves, so the inbound event
  contract (ADR 0002) is unaffected by this decision.
- Each layer gets its own RBAC scope, lifecycle policy and retention — a source copy and a derived
  artifact have genuinely different retention needs.
- Rejected rows become durable and inspectable instead of vanishing into a dead-letter queue.

**Negative / required work**
- `processing-func` renames its output target and writer: `Program.cs:152`,
  `OneLakeBronzeWriter.cs` → `SilverWriter` (+ unit tests), `ProcessDatasetCommandHandler.cs:117-120`,
  `local.settings.json:15`, `local.settings.json.template:13`, `scripts/seed-azurite.js:13`,
  root `.env.example:43`.
- The outbound event `dataset.bronze.available` is named after a layer and must be renamed; ADR 0002
  decouples event names from layer names so this cannot recur.
- Stale documentation must be corrected: `src/adls_store.py:44`,
  `services/ingestion-func/CLAUDE.md:10`, and the obsolete layout in
  `specs/002-pvdaq-historical-ingestion/contracts/work-item-message.json:42`.
- **Row-level quarantine is new behaviour, not a rename.** `processing-func` currently fails a whole
  file on any validation failure (`ProcessDatasetCommandHandler.cs:94-100`); it must instead partition
  the record set into accepted and rejected, and write both.
- **Silver repartitioning changes existing paths.** Switching from processing date to data date means
  the partition key must come from the mapped timestamp field, and any already-written silver data is
  laid out under the old scheme.
- **Retiring `pvdaq-dead-letter` removes a queue other things may watch.** It must be removed from the
  emulator config, IaC and both services' settings, not merely left unused.

**Positive (failure routing)**
- One reject destination per category across both services, instead of three overlapping mechanisms.
- A data-quality problem no longer parks itself in an infrastructure queue where redelivery is futile.
- Row-level handling means one bad row no longer costs an entire file's worth of good readings.

**Forward compatibility (ADR 0006)**
- The quarantine **reason-code vocabulary must be open and extensible**, so `UNMAPPED_SCHEMA` can be
  added without a contract break.
- Quarantine records **must retain full source identity** (site, device, category, source URI, version)
  and the `correlation_id`, so a file can be re-driven once a mapping is published.

---

## Amendment (proposed, not accepted) — Bronze object name = source object name

- **Status:** Proposed — raised by the Contract Owner for review; not decided, not scheduled.
- **Owner of the decision:** whoever owns ADR 0001 acceptance (`docs/agent-fleet.md` §3.4) — this
  section documents the problem and one candidate fix, it does not adopt it.

### Problem

`historical_worker` names the bronze CSV object by *synthesising* a path from `category` and a
version counter, not from the OEDI source object's own name:

```
source=pvdaq/dataset={site_id}_{category}/ingestion_date={date}/{site_id}_{category}_v{n}.csv
```
(`services/ingestion-func/function_app.py:97-101`, `_adls_path`)

`category` comes from `extract_category(file_name, site_id)`
(`services/ingestion-func/src/oedi_historical_client.py:32-69`), whose regex strips a trailing
`_data` or `_data_{start}_{end}` suffix — but only when the date range is hyphenated
(`\d{4}-\d{2}-\d{2}`). The real OEDI historical filenames use compact `YYYYMMDD` dates with no
separators (e.g. `9068_ac_power_data_20240101_20250430.csv`), which the regex does not match
(`oedi_historical_client.py:67`). Today that means the whole `_data_20240101_20250430` suffix
survives into `category`, so this file and the plain `9068_ac_power_data.csv` land at different
paths — no collision **today**, but only by accident.

`version` is resolved independently, per **exact S3 key**:
`existing_versions = await tracker.get_versions(site_id, s3_key)` (`function_app.py:704-705`).
Two *different* source files that both correctly reduce to the same `category` — which is the
documented, intended behaviour once the regex above is fixed (`9068_ac_power_data.csv` and
`9068_ac_power_data_20240101_20250430.csv` are both meant to be category `ac_power`) — would each
independently resolve `version = 1` on first ingestion, because `get_versions` has never seen
*their* `s3_key` before. Both would then write to the identical bronze path:
`source=pvdaq/dataset=9068_ac_power/ingestion_date=2026-09-28/9068_ac_power_v1.csv` — the second
write **silently overwrites** the first. Fixing the date-format regex in isolation would turn a
latent bug into an active data-loss bug on the very next historical run that touches a
multi-file category.

### Proposed decision

**Bronze object name = source object name.** Use the OEDI source file's own basename as the
bronze object name, verbatim, instead of synthesising `{site_id}_{category}_v{n}.csv`. Each
distinct source file already has a name that is unique-by-construction within the bucket, so two
different files can never collide regardless of how `category` is computed or grouped.
`category`/`dataset_id` remain useful as the **prefix** for grouping and querying, but stop being
part of the *object's own* name.

Re-ingesting the identical `s3_key` (a genuine re-run, not a different file) is the one case that
still needs disambiguation on the same `ingestion_date`; the proposal is to append `_v{n}` to the
source filename **only when `version > 1`**, so the common case (first ingestion of any file)
needs no synthetic suffix at all and the rare case (same-day re-run of the same file) stays
disambiguated without inventing a name for files that never had a collision risk in the first
place.

### Before / after `storage_path` examples

Two real source files for site 9068, category `ac_power` (one current-window, one historical
date-range chunk), first ingested on the same day:

| | Before (current scheme) | After (proposed) |
| :--- | :--- | :--- |
| `9068_ac_power_data.csv` | `.../bronze/source=pvdaq/dataset=9068_ac_power/ingestion_date=2026-09-28/9068_ac_power_v1.csv` | `.../bronze/source=pvdaq/dataset=9068_ac_power/ingestion_date=2026-09-28/9068_ac_power_data.csv` |
| `9068_ac_power_data_20240101_20250430.csv` | `.../bronze/source=pvdaq/dataset=9068_ac_power/ingestion_date=2026-09-28/9068_ac_power_v1.csv` **← same path, collides once the category regex is fixed** | `.../bronze/source=pvdaq/dataset=9068_ac_power/ingestion_date=2026-09-28/9068_ac_power_data_20240101_20250430.csv` |
| same file, re-ingested same day (2nd time) | `..._v2.csv` | `9068_ac_power_data_v2.csv` |

### What in `contracts/` and `examples/` would change

- `contracts/dataset-available.v1.json` — **no pattern change.** `data.storage_path`'s
  `^https?://[^ ]+$` constraint doesn't encode a filename shape, so this proposal doesn't touch
  the schema itself.
- `contracts/examples/dataset-available.v1/*.json` — **7 examples** currently embed the
  `_v{n}.csv` convention in their `storage_path` (`valid-minimal-local.json`,
  `valid-rerun-cloud-with-additive-device-id.json` and 5 `invalid-*.json` fixtures unrelated to
  this specific field). Regenerating them isn't required for schema validity (the pattern still
  matches either naming scheme), but they'd stop reflecting the real producer output and should
  be refreshed for accuracy — `valid-rerun-cloud-with-additive-device-id.json`'s `..._v3.csv` is
  the one that specifically exercises the re-ingest-same-key case this proposal keeps a version
  suffix for.
- **New example needed** (regardless of examples above): a `dataset-available.v1` pair
  demonstrating the two-source-files-one-category scenario producing two distinct
  non-colliding `storage_path` values — this is the regression lock for the bug this proposal
  fixes; nothing today exercises it.
- `contracts/metadata-file.v1.json` and its examples — **no shape change.** `dataset_id` and
  `version` are unaffected; only the bronze CSV's own object name changes.

### Task, if accepted

Tracked as **R2.7** in `docs/contract-migration.md` (ingestion-func), gated on this amendment
being accepted — not yet actionable.

---

## Amendment (accepted) — Silver object naming per source, and reserved `_quality/` / `_state/` prefixes

- **Status:** Accepted
- **Date:** 2026-12-16
- **Owner:** Contract Owner (`docs/agent-fleet.md` §3.4)
- **Affects:** `processing-func` (spec 003, R3.5, R3.9, R3.10); readers of `silver`. No change to
  `contracts/` — see "Contract impact" below.

### Problem (evidence)

The Decision above partitions `silver` by data date but leaves the *object name* implicit. The current
writer uses one fixed name per partition: `{dataset_id}/{date}/data.parquet`, and each write **deletes
and replaces** that blob (`SilverWriter.cs:39,45-54`). The R3 audit (`docs/contract-migration.md`, "R3
status") found that this loses data:

- **Overwrite across sources.** `dataset_id` is `{site_id}_{category}` (`ProcessDatasetFunction.cs:104`),
  so any two source files of the same category processed for the same date replace each other; the
  second file's rows silently overwrite the first's. Moving the partition key to data date does not fix
  this, because two files can cover the same data date.
- **Site 9068 has `_v1` and `_v2` copies** of the same source files in the full ingest: the same logical
  source is delivered more than once and must replace itself, not its neighbours.
- **Date-range chunks of one category share a `dataset_id` by design** (see the bronze amendment above),
  so several distinct source files per `dataset_id` are the normal case, not an edge case.

### Decision

1. **Silver objects are named `{dataset_id}/{data_date}/{source_object_id}.parquet`.**
   - `data_date` is the **UTC date of the records** (ADR 0001 Decision above), `yyyy-MM-dd`: each
     record's own timestamp normalised to UTC (an explicit offset is converted; a timestamp without one is
     assumed UTC), never processing time.
   - `source_object_id` is the **first 16 lowercase hex characters of SHA-256 over the UTF-8 bytes of
     `data.source_url`**, exactly as received in the `dataset-available` event. The version is not part
     of the hash, so `_v1`/`_v2` of one file share a `source_object_id` and replace each other, while
     distinct files and date-range chunks differ.
   - There is **one object per source file per data date**. A source file spanning two dates writes two
     objects. A re-run replaces **only its own objects** (same `source_object_id`); objects written by
     other source files for the same `dataset_id` and date are never touched.
   - **Stale partitions are removed.** When a newer version of a source no longer produces a date that an
     earlier version wrote, the objects the earlier version left in those partitions are deleted (using
     the `partitions` list in that source's state record). Only the same `source_object_id` is ever deleted.
2. **`silver_path` in `dataset-validated.v1` names the `{dataset_id}/` prefix, not a single file.** It is
   the blob-endpoint URI of `silver/{dataset_id}/`, and `data.quality_ref` is the blob URI of the quality
   record. This is a partition root and a prefix may hold many objects. **No contract change:** the schema already
   describes `silver_path` as the partition root.
3. **`_quality/` and `_state/` are reserved top-level prefixes inside `silver`.** They are not
   telemetry. A dataset id must never begin with `_`, and readers of `{dataset_id}/*/*.parquet` never see
   them. Layout, as produced by `processing-func` (`specs/003-silver-quarantine-quality/contracts/storage-layout.md`):

   | Path (in `silver`) | Content | Written |
   | :--- | :--- | :--- |
   | `_quality/{dataset_id}/{source_object_id}/v{version}.json` | quality record | overwrite |
   | `_state/events/{event_id}.json` | event-processed marker | create, after success |
   | `_state/sources/{dataset_id}/{source_object_id}.json` | latest successful version per source key and its `partitions` list, plus an optional `claim` `{event_id, version, expires_at}` taken before the first write and cleared by the success write | replace with ETag condition (claim and success are both conditional) |

   State markers are written after the outbound event and never before; a failed run leaves none. Nothing
   uses rename or directory operations (ADR 0005); publication is still signalled by the event only.
   This amendment only registers the prefixes and layouts; the decision to keep processing state as blobs
   under `silver/_state/` is the separate, still proposed ADR 0007 draft (spec 003 `research.md`, D3 and
   Appendix A), and is not adopted here.
4. **One-time reset.** `silver` is **emptied once, before the first run with the new layout**. Silver is
   derived data and is rebuilt from `bronze`, so no migration of `{dataset_id}/{date}/data.parquet` objects
   is attempted. After the reset the old and new layouts never coexist.

### Consequences

- Concurrent or repeated processing of different source files of one category no longer overwrite each
  other; idempotent re-runs of one file stay confined to that file's objects.
- Readers must list `{dataset_id}/` recursively and must not assume one file per date.
- Operators must run the one-time `silver` reset before deploying the new layout. This is operational
  and is not automated by this amendment.
- Spec 003 owns the implementation (R3.5 naming, R3.9 quality record, R3.10 state markers). The layout
  table above is the registered contract; the spec's `storage-layout.md` must not diverge from it.

### Contract impact

None. `contracts/dataset-validated.v1.json` is unchanged: `silver_path` was already a partition root and
`data.quality_ref` already points at the quality record. `source_object_id` is internal to the at-rest
layout and is not carried in any message.
