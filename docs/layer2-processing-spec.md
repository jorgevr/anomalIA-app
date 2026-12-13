# Layer 2 — Processing specification (bronze → silver)

> **Status:** Brief, input to `/speckit.specify` run inside `services/processing-func`
> (specs live per service, AGENTS.md §3). Current milestone (see `platform-constitution.md` §8).
> **Service:** `processing-func` (.NET 10 isolated worker).
> **Deployment (decided 2026-12-13):** everything in this brief, including quality and gap detection,
> lives in the **same function app** (`processing-func`). This supersedes processing-func specs 001/002,
> which put silver, quality and gaps in a separate function.
> **Spec split:** spec 003 = FR-1..FR-14 (message handling, quarantine, silver by data date, quality
> record). Spec 004 = FR-15..FR-18 (gap detection), a second function in the same app triggered by
> `dataset-validated`. 004 starts only after 003 is merged.
> **Contracts:** this spec does **not** define message or storage contracts. It references
> `contracts.md` and ADRs 0001–0006. Where a contract is still "target", the migration task in
> `contract-migration.md` is the delivery vehicle.

---

## 1. Goal

Turn every bronze dataset into trusted, canonical silver telemetry plus a measurable quality and gap
record, with **no silent drops** and **deterministic, idempotent** behaviour. Layer 3 must be able to
trust silver without re-validating it.

## 2. Scope

**In scope**

- Consuming `solar.pvdaq.dataset.available.v1` (contracts.md §2.1).
- Envelope/contract validation; routing unprocessable messages to the broker DLQ.
- Reading the bronze object; resolving the schema mapping; parsing.
- Normalisation: UTC timestamps, canonical units, canonical column names, typed values.
- Row validation and deduplication; row-level quarantine with reason codes.
- Writing silver Parquet partitioned by **data date**.
- Quality assessment (Silver Quality).
- Deterministic gap detection, classified by source class.
- Publishing `solar.pvdaq.dataset.validated.v1` (contracts.md §2.2, target).
- Idempotency, retries, observability.

**Out of scope (do not build in this milestone)**

- Any ML model, anomaly detection or gap *classification beyond the deterministic rules in §6*.
- The recovery loop (recovery request event, retry scheduling, re-ingestion) — backlog.
- Imputation of missing data.
- Per-device fingerprint mapping (ADR 0006, deferred) — but do not preclude it.
- Manuals, RAG, specification catalog, Gold.

## 3. Inputs

| Input | Source | Reference |
| :--- | :--- | :--- |
| Dataset-available event | Queue `raw-energy-events` | contracts.md §2.1, ADR 0002 |
| Bronze object + `metadata.json` | Container `bronze` | ADR 0001, contracts.md §3 |
| Schema mapping | Schema registry (separate storage account) | contracts.md §5.2, ADR 0006 |
| Dataset configuration (expected frequency, source class) | **Open — see §8** | — |

## 4. Outputs

| Output | Destination | Reference |
| :--- | :--- | :--- |
| Canonical telemetry | `silver`, Parquet, partitioned by data date | ADR 0001 |
| Rejected rows / unparseable files | `quarantine`, rows + `reason.json` | ADR 0001 |
| Quality record (incl. gaps) | `silver` quality area — layout §5.3 | this spec |
| Dataset-validated event | Queue `dataset-validated` (target name) | contracts.md §2.2, ADR 0002 |
| Unprocessable messages | DLQ of `raw-energy-events` | ADR 0001 |

## 5. Functional requirements

### 5.1 Message handling

- **FR-1** Validate the CloudEvents envelope and `type` against the contract registry. Invalid envelope
  or unknown type → DLQ with a distinct reason. Never quarantine a message.
- **FR-2** If the bronze object cannot be read (missing, unauthorised, unreachable) → DLQ.
- **FR-3** Messages are completed explicitly (`autoComplete: false`); a message is completed only after
  silver, quarantine, quality and the outbound event are durably written.

### 5.2 Transformation

- **FR-4** Resolve the mapping from the registry. No mapping → today DLQ (current behaviour); target
  per ADR 0006 is quarantine with `UNMAPPED_SCHEMA`. Do not hard-code anything that blocks the target.
- **FR-5** Normalise timestamps to UTC (record the source timezone assumption in the quality record),
  units to canonical units (keep source unit in lineage), and column names to the canonical model.
- **FR-6** Validate each row: required fields, types, physical ranges defined in the mapping, timestamp
  sanity (not in the future, not before the source's known start).
- **FR-7** Deduplicate on `(device/site, signal, timestamp)`; duplicates with identical values are
  dropped and **counted**; duplicates with conflicting values are quarantined (`DUPLICATE_CONFLICT`).
- **FR-8** Row-level quarantine: invalid rows go to `quarantine` with a reason code from an **open,
  extensible** vocabulary, full source identity (site, device, category, source URI, version),
  `correlation_id` and `traceparent`. File-level quarantine only when no row is recoverable.
- **FR-9** Invariant, checked in code and emitted as a metric:
  `silver rows + quarantine rows + identical-duplicate rows = bronze source rows`.
- **FR-10** Silver is partitioned by the data date of each record. A re-run must land in the same
  partitions and overwrite/replace deterministically, never append duplicates.

### 5.3 Quality assessment (Silver Quality)

- **FR-11** For each processed dataset version, write one quality record containing at least:
  `dataset_id`, `version`, `correlation_id`, source class, row counts (source / silver / quarantine /
  duplicates), quarantine counts by reason code, observed time range, and per series: expected
  frequency, `frequency_source` (`declared` | `inferred`), completeness ratio, processing timestamp,
  mapping version. Gaps are added by spec 004 (§6).
- **FR-11a Expected frequency** (decision D1). Per series, infer the median interval between
  consecutive timestamps and snap it to the nearest standard step (1, 5, 10, 15, 30, 60 min).
  Record it with `frequency_source = "inferred"`. If the mapping declares a frequency, use it
  (`"declared"`) and, when the inferred step differs, set `frequency_mismatch = true`. A series with
  fewer than 3 timestamps gets `frequency_source = "undetermined"` and no gap detection.
- **FR-12** Quality is deterministic and has no dependency on any ML/AI service.
- **FR-13** Physical format and location of the quality record is decided in `/plan` (Parquet in a
  `silver` quality prefix is the default proposal). It is **not** an event payload; the outbound event
  carries a reference to it (decision D3: **yes, now**). Adding it is an additive minor version of
  `dataset-validated.v1`, done first as a Contract Owner task; spec 003 depends on it.

### 5.4 Publication

- **FR-14** Publish `solar.pvdaq.dataset.validated.v1` with the silver path and record count
  (`record_count` may be 0, ADR 0001). Publish only after all writes succeed.

## 6. Gap detection

A gap is a **measurable fact**: an interval where, for a given device/signal, consecutive timestamps
are further apart than the expected frequency × tolerance.

- **FR-15** Detect gaps per series within the dataset's observed range. A gap is any interval between
  consecutive timestamps longer than **1.5 × the expected frequency** (at least one reading missed;
  decision D2). Gaps spanning dataset boundaries are detected only when prior silver for that series
  exists (otherwise flagged `boundary_unknown`).
- **FR-15a Severity** by gap duration (decision D2): `minor` < 1 h, `major` 1 h to < 24 h,
  `critical` ≥ 24 h. Severity is a label on the gap, not a detection threshold: every gap above
  1.5× frequency is recorded. "Investigate" queues filter on severity.
- **FR-16** Each gap record: series identity, `gap_start`, `gap_end`, duration, expected frequency,
  `frequency_source`, missing interval count, severity, `possible_diurnal`, detection rule version.
- **FR-17** Deterministic classification only, driven by the source class
  (`platform-constitution.md` §5):

  | Source class | Classification | Action in Layer 2 |
  | :--- | :--- | :--- |
  | `historical-static` (PVDAQ) | `source_intrinsic` | Record only. Never request re-ingestion. |
  | `live-recoverable` | `recoverable_candidate` | Record only in this milestone. Recovery is backlog. |

- **FR-18** Night-time gaps are **flagged, never suppressed** (decision D4). Set
  `possible_diurnal = true` when the gap lies entirely within the site's configurable night window,
  default **20:00–06:00 site-local time** (site timezone from the dataset configuration; UTC offset
  recorded). No gap is dropped on this basis. A solar-elevation rule (NOAA solar-position algorithm
  using PVDAQ site latitude/longitude) replaces the fixed window later as its own task.

## 7. Non-functional requirements

- **NFR-1 Idempotency.** Processing the same `(dataset_id, version)` twice produces identical silver,
  quarantine and quality outputs and does not publish a second distinct event (same CloudEvents `id`).
- **NFR-2 Observability** (ADR 0003). Spans and logs carry `correlation_id` and the real
  `traceparent`. Metrics: rows in/out per destination, quarantine by reason, gaps detected, processing
  duration, DLQ count.
- **NFR-3 Resilience.** Transient storage/broker failures retry with backoff; exhausted retries go to
  the DLQ via the broker, never swallowed.
- **NFR-4 Local parity** (ADR 0005). Everything runs against Azurite and the Service Bus emulator.
- **NFR-5 Performance.** Defined in `/plan` once real file sizes are measured; no premature tuning.

## 8. Open decision — metadata / control plane

The overview named PostgreSQL but never specified it. Layer 2 needs, at minimum:

1. **Dataset configuration:** expected frequency per series, source class, timezone assumption.
2. **Idempotency state:** which `(dataset_id, version)` have been processed, and the outcome.
3. **Series continuity:** last silver timestamp per series, for cross-dataset gap detection (FR-15).

Options, to decide before `/plan`:

| Option | For | Against |
| :--- | :--- | :--- |
| JSON config in the schema registry + derive state from silver/quality outputs | No new infrastructure; fits ADR 0005 | Continuity lookups scan storage; weaker for later Layer 5 needs |
| Azure Table Storage | Cheap, Azurite-supported, key-value fits 1–3 | Poor for relational queries later |
| PostgreSQL | Strong for Layer 5 decisions, catalog, specification versions | New infra now, local container, migrations |

**Recommendation:** start with option 1 (config in registry, state derived from outputs) for Layer 2
and record an ADR. Introduce PostgreSQL when Layer 5 or the specification catalog actually needs it.
Do not let this decision block FR-1 to FR-14.

## 9. Acceptance criteria

1. A valid PVDAQ dataset produces silver Parquet partitioned by data date, a quality record and one
   `dataset-validated` event.
2. A dataset with N invalid rows yields N quarantine rows with reason codes, the rest in silver, and
   the FR-9 invariant holds.
3. An unparseable file is quarantined at file level; the message is completed, not dead-lettered.
4. An invalid envelope, unknown event type or unreadable bronze object goes to the DLQ with a distinct
   reason.
5. Reprocessing the same event twice yields byte-identical silver and quality outputs and no duplicate
   rows.
6. A synthetic series with a removed interval produces exactly one gap record with correct bounds; for
   a PVDAQ series it is classified `source_intrinsic` and no recovery event is emitted.
7. Quality and gap detection run with no ML/AI service available.
8. All of the above pass locally against Azurite and the Service Bus emulator.
9. Tests cover: empty file, header-only file, all rows invalid (`record_count = 0`), mixed timezones,
   duplicate conflicts, out-of-order timestamps, unit conversion, and a gap at a dataset boundary.
10. Acceptance criteria 6–7 belong to spec 004; criteria 1–5 and 8–9 to spec 003.
11. On a 5-min series: a 15-min gap is `minor`, a 2 h gap `major`, a 30 h gap `critical`; one between 21:00
    and 05:00 site-local has `possible_diurnal = true` and is still recorded (spec 004).

## 10. Decisions (2026-12-13)

| # | Question | Decision |
| :--- | :--- | :--- |
| D1 | Where is expected frequency defined per series? | Inferred per series (median interval snapped to a standard step) and recorded; optional declared value in the mapping overrides it; mismatch flagged (FR-11a). |
| D2 | Gap tolerance | Detect any interval > 1.5 × expected frequency. Severity by duration: minor < 1 h, major 1–24 h, critical ≥ 24 h. A one-day threshold was rejected: it hides recurring multi-hour outages (FR-15, FR-15a). |
| D3 | Quality record reference in `dataset-validated`? | Yes, now, as an additive minor version via a Contract Owner task before spec 003 (FR-13). |
| D4 | Daylight rule for PV signals | v1: flag `possible_diurnal` for gaps entirely inside a configurable site-local night window (default 20:00–06:00); never suppress. Solar-elevation rule later (FR-18). |
| D5 | Same function app or separate? | Same app (`processing-func`). Quality is written in the processing pass (spec 003); gap detection is a second function in the same app on `dataset-validated` (spec 004). |
