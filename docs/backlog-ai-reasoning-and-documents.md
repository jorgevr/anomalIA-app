# Backlog — Analytics, recovery loop, AI reasoning and technical documents

> **Status:** PARKED. Nothing in this file is in scope for the current milestone (Layer 2).
> Agents must not implement anything here unless a task explicitly pulls it in.
> Order of delivery is set in `platform-constitution.md` §8. Principles in that file apply to
> everything here.

---

## A. Layer 3 — Analytics (roadmap step 3)

### A.1 Use cases

- **Telemetry anomalies:** sudden voltage/temperature spikes, abnormal pressure, unexpected generation
  changes, deviation from historical patterns.
- **Predictive maintenance:** rising inverter temperatures, abnormal voltage patterns, increasing
  communication errors, repeated connection drops, performance degradation. Outputs: failure
  probability (24/48 h), remaining useful life, severity, recommended action.

### A.2 Progressive approach

| Capability | Initial approach | Future evolution |
| :--- | :--- | :--- |
| Telemetry anomalies | Statistical thresholds, z-score, rolling percentiles | Isolation Forest, LSTM autoencoder |
| Gap classification | Deterministic rules (Layer 2, FR-17) | Context-aware classifier for `live-recoverable` sources |
| Imputation | Linear interpolation, always flagged as estimated | Model-based estimation |
| Predictive maintenance | Historical trend analysis | Failure probability and RUL models |
| Root cause | Rules and historical correlations | RAG + LLM (section C) |

Rules: Layer 3 consumes silver and Silver Quality only. It never treats low-quality data as an
anomaly signal without consulting the quality record. Every result persists model/rule version,
confidence and input references.

## B. Recovery loop for `live-recoverable` sources (roadmap step 4)

Only meaningful once a `live-recoverable` source exists. `historical-static` sources (PVDAQ) never
enter this loop.

1. Layer 2 records a gap as `recoverable_candidate` (already in the Layer 2 spec).
2. Layer 5 (Decision Engine) evaluates it: wait, ignore, impute, retry or escalate.
3. If retry: publish a **recovery request** event with the missing window.
   - The name `dataset.rerun.requested` in the old overview is a placeholder. The real type must follow
     ADR 0002 naming and be added to `contracts.md` by the Contract Owner.
   - Service Bus is Basic tier (queues only): a dedicated queue is needed.
4. Ingestion fetches the window and writes a **new immutable bronze version**, then emits the normal
   dataset-available event.
5. Layer 2 reprocesses; the original gap is reassessed and its outcome recorded.
6. Recovery attempts and outcomes become history for adaptive policies later.

Separation: processing detects, the decision engine decides, ingestion executes, processing verifies.

Do not confuse this with **reprocessing / re-drive** of a bronze file (e.g. after a new mapping is
published, ADR 0006). Re-drive does not fetch from the source and is allowed for every source class.

## C. Layer 4 — AI-assisted root-cause analysis (roadmap step 6)

Combine the detected anomaly, historical telemetry, the asset Digital Passport, manufacturer manuals,
maintenance documentation and operational context. An LLM explains possible causes, cites the
supporting documentation and suggests diagnostic steps. It must separate measured facts from
hypotheses, and it must never invent thresholds, fault codes or recommendations.

## D. Layer 5 — Decision and orchestration (roadmap steps 4 and 7)

Evaluate Layer 3/4 outputs against business rules; persist decisions; start recovery, alert or
maintenance workflows (Durable Functions is the candidate). Operational actions require policy and,
where appropriate, human approval. Gold stores the outcomes; the decision engine is a service, not a
storage layer. Probably the point where a relational control plane (PostgreSQL) is justified. See
Layer 2 spec §8.

## E. Data sources still to onboard

| Source | Purpose | Class |
| :--- | :--- | :--- |
| PVOutput.org | Solar generation | `live-recoverable` (to confirm) |
| OpenEI | Energy datasets and context | to classify |
| Weather APIs | Environmental context | `live-recoverable` (to confirm) |
| Grid/market APIs | External operational context | to classify |
| Transformer DGA / thermal datasets | Benchmarking transformer models | acquisition needed |

---

## F. Technical-document knowledge pipeline (roadmap step 5)

The following is moved verbatim from the original overview (§13) so nothing is lost. Two adjustments
apply on top of it:

- **Event names** in F.9 are placeholders. They must be renamed per ADR 0002 and registered in
  `contracts.md` before implementation.
- **Roadmap position:** this pipeline comes **after** the first anomaly models, not before (see
  `platform-constitution.md` §8). Layer 3 must work without approved specifications. Specifications
  sharpen it; they are not a prerequisite.

### F.0 Manufacturer Technical Documentation and Device Failure Risk

### F.1 Objective

The platform must use manufacturer technical documentation to understand the operating limits, environmental constraints, alarms and failure-related conditions of each supported device model.

A key use case is identifying equipment that may be at increased risk of failure because it is operating outside its recommended conditions. For example, an inverter may show persistently elevated internal temperature, a rising temperature trend or repeated thermal alarms.

Manufacturer manuals provide the technical context needed to interpret telemetry correctly. A temperature value that is normal for one device model may be abnormal for another.

This capability must support two complementary outcomes:

1. **Machine-readable technical constraints for analytics:** validated operating limits and device specifications that Layer 3 can consume directly.
2. **Document-grounded explanations:** original manuals and relevant passages that Layer 4 can retrieve to explain anomalies and support troubleshooting.

### F.2 Layer ownership

The technical-document capability is primarily a **Layer 4 — Context & AI Reasoning** capability, but it must expose validated structured specifications to **Layer 3 — AI/ML Analytics**.

| Component | Responsibility |
|---|---|
| Technical-document ingestion pipeline (logical sub-capability of Layer 4) | Discover or receive manuals, download documents, identify manufacturer/model, calculate checksums and retain source provenance. |
| Bronze document storage | Preserve the original manual as an immutable source artifact, with ingestion metadata. |
| Document extraction and indexing | Extract text, tables and relevant sections; split content into retrievable chunks; create search/vector indexes. |
| Technical specification extraction | Extract candidate operating limits, alarm thresholds, derating conditions and other technical parameters into a structured format. |
| Specification validation and catalog | Validate extracted values and provenance, version them, associate them with device models and make approved specifications available to Layer 3. |
| Layer 3 — AI/ML Analytics | Compare telemetry and derived features against applicable specifications; detect abnormal operation and estimate risk. |
| Layer 4 — RAG and AI reasoning | Retrieve the relevant manual passages and asset context to explain detected conditions, cite evidence and suggest diagnostic steps. |
| Layer 5 — Decision & Orchestration | Apply operational policies and determine whether to alert, increase monitoring, create an incident or recommend an inspection. |

The manual itself is not a telemetry dataset and should not be processed by the ordinary Bronze-to-Silver telemetry pipeline. It needs a document-oriented ingestion and indexing workflow. It can still use the same event-driven, traceable and immutable-storage principles.

### F.3 Document ingestion and knowledge preparation workflow

The platform should implement a document-ingestion workflow separate from telemetry ingestion, while reusing shared infrastructure where appropriate (object storage, messaging, observability, identity and metadata conventions).

1. **Discover or receive a document**
   - Obtain the manual from an approved manufacturer source, an authorized URL or a user-provided document.
   - Do not assume that a document found online applies to every device from that manufacturer.
   - Record the source URL or submission origin and retrieval timestamp.

2. **Identify the document**
   - Extract manufacturer, product family, model identifiers, document title, revision/version, publication date and language where available.
   - Associate the document with the applicable device model or model family.
   - Keep the association unresolved if the model cannot be identified confidently.

3. **Preserve the original**
   - Store the original PDF or other source document immutably in the document area of Bronze.
   - Record checksum, file size, media type, source, ingestion timestamp and document identity.
   - A changed manual or revision must create a new version rather than overwrite the previous artifact.

4. **Extract and index content**
   - Extract text, tables, headings, warnings, footnotes and page references.
   - Preserve page/section provenance for every extracted passage.
   - Create searchable chunks and embeddings for Layer 4 retrieval.
   - Handle scanned PDFs with OCR where necessary, and record extraction quality or failures.

5. **Extract candidate technical specifications**
   - Identify operating temperature ranges, maximum/minimum limits, alarm thresholds, derating curves, environmental constraints, electrical limits and relevant maintenance guidance.
   - Capture the exact parameter meaning, units, conditions and source location.
   - Treat extracted values as candidates, not automatically approved operational rules.

6. **Validate and publish**
   - Validate units, ranges, parameter semantics, model applicability and source evidence.
   - Route ambiguous, conflicting or safety-relevant values for human review or an authoritative manufacturer-data check.
   - Publish only approved specifications to the structured technical-specification catalog consumed by Layer 3.
   - Retain rejected, pending and superseded candidates for traceability; do not silently discard their provenance.

7. **Make the knowledge available**
   - Layer 3 reads approved, structured specifications.
   - Layer 4 retrieves the original manual passages and related Digital Passport information for explanations.
   - Layer 5 consumes the resulting risk assessment and evidence to apply operational policies.

### F.4 Storage and data organization

Use distinct representations for the original document, searchable knowledge and validated structured specifications.

| Representation | Suggested location | Purpose |
|---|---|---|
| Original manual and source metadata | Bronze document area | Immutable source of truth, audit and reprocessing. |
| Extracted text, tables and page/section references | Document-processing output / knowledge preparation area | Reproducible extraction and traceability. |
| Searchable chunks and embeddings | Layer 4 knowledge index (e.g. Azure AI Search or pgvector) | Semantic and keyword retrieval for RAG. |
| Candidate and approved technical specifications | Versioned technical-specification catalog (metadata/control plane or suitable Silver reference-data area) | Machine-readable limits for analytics, with validation status and provenance. |
| Anomaly, risk and explanation outcomes | Gold and the appropriate operational stores | Auditable detection results, risk assessments, explanations and actions. |

Do not treat vector embeddings as the authoritative source for numeric limits. Layer 3 must consume structured, validated values, not infer safety thresholds from retrieved prose at inference time.

The specification catalog should be versioned. A new manual revision or corrected extraction must not silently change the thresholds used by an already-running analysis. Each risk assessment should record which specification version it used.

### F.5 Structured technical specification model

The following is an illustrative starting schema, not a final domain contract. It must be refined through the project specifications and validated against real manufacturer manuals.

```json
{
  "specificationId": "spec-example-001",
  "manufacturer": "Example Manufacturer",
  "productFamily": "Example Inverter Family",
  "deviceModel": "Inverter Model X",
  "parameter": "internal_temperature",
  "displayName": "Internal operating temperature",
  "unit": "Cel",
  "operatingLimits": {
    "recommendedMin": 0,
    "recommendedMax": 45,
    "maximumPermitted": 60
  },
  "conditions": {
    "measurementLocation": "inside inverter enclosure",
    "operatingMode": "normal operation"
  },
  "applicability": {
    "hardwareRevision": null,
    "firmwareVersions": [],
    "region": null
  },
  "source": {
    "documentId": "doc-example-001",
    "documentRevision": "Rev. 3",
    "page": 42,
    "section": "Operating Conditions",
    "quotedEvidence": "Illustrative extracted evidence"
  },
  "validation": {
    "status": "pending",
    "validatedBy": null,
    "validatedAt": null
  },
  "effectiveFrom": null,
  "supersedesSpecificationId": null
}
```

Implementation requirements:

- Use explicit, standardized units and support unit conversion without losing the source unit/value.
- Distinguish ambient temperature, enclosure temperature, heatsink temperature, component temperature and other measurement locations. Do not compare unlike measurements.
- Support ranges, thresholds, conditional limits, duration requirements, hysteresis, derating curves and alarm levels; a single maximum number is not sufficient for every device.
- Store source document revision, page/section and evidence for each extracted specification.
- Associate specifications with manufacturer, product family, exact model and, where applicable, hardware revision, firmware version, region and operating mode.
- Represent unknown or unavailable values as unknown; do not invent defaults.
- Keep extraction confidence separate from validation/approval status. High extraction confidence does not by itself make a value authoritative.
- Allow multiple specifications for the same parameter when they apply under different conditions, and define deterministic applicability rules.

### F.6 Layer 3 — Using technical specifications for anomaly detection and risk

Layer 3 must combine telemetry with the applicable approved technical specifications and relevant operating context.

For a temperature-related example, the analytics pipeline should:

1. Resolve the telemetry signal to the correct asset, device model and measurement location.
2. Retrieve the applicable approved temperature specification for that model and operating context.
3. Check telemetry quality and freshness before evaluating risk.
4. Compare current values and trends with recommended ranges, alarm thresholds, maximum permitted values and any applicable derating rules.
5. Evaluate persistence and rate of change, not just a single sample. Apply manufacturer-defined durations and hysteresis when available.
6. Incorporate contextual features such as ambient temperature, load, operating mode, cooling status and historical baseline when available.
7. Produce a structured detection/risk result with severity, evidence, confidence and model/specification versions.
8. Send the result to Layer 4 for explanation and Layer 5 for policy-based action.

A value exceeding a recommended operating range is not automatically proof that the device is about to fail. The platform must distinguish at least:

- **Operating condition deviation:** outside a recommended range, but not necessarily an immediate fault.
- **Manufacturer alarm/limit condition:** a documented alarm or limit has been reached.
- **Elevated failure risk:** a model or risk rule estimates increased likelihood of failure based on multiple signals, persistence and context.
- **Confirmed failure:** supported by an explicit fault state or confirmed maintenance/incident evidence.

Do not label an asset as likely to fail solely because one temperature sample crosses a threshold. Risk models should account for duration, trend, device context, telemetry quality and corroborating signals. Where evidence is insufficient, report uncertainty rather than inventing a probability.

### F.7 Layer 4 — RAG explanation and evidence

When Layer 3 detects an abnormal condition or elevated risk, Layer 4 should retrieve relevant evidence from:

- The exact device model's approved technical documentation.
- The applicable technical-specification record.
- The asset Digital Passport.
- Related alarm/fault-code descriptions.
- Historical anomalies, maintenance records and incidents.
- Relevant operating context supplied by the platform.

The LLM should produce an evidence-grounded explanation that:

- Describes what was detected and over what time window.
- Identifies the applicable manufacturer limit or operating guidance.
- Distinguishes measured facts from hypotheses.
- Explains plausible causes without presenting speculation as confirmed diagnosis.
- References the document title/revision and page or section.
- Suggests diagnostic checks or maintenance guidance supported by the retrieved material.
- Explicitly states when the manual does not provide enough information.

The LLM must not invent thresholds, fault codes, causes or manufacturer recommendations. If retrieved passages conflict with the approved structured specification, the system should flag the conflict for review rather than silently choosing one.

### F.8 Example end-to-end scenario: inverter overheating

The following values are illustrative only and must not be used as real device thresholds.

1. The document pipeline stores and indexes the manual for the exact inverter model.
2. It extracts a candidate recommended operating range and maximum temperature from a cited manual section.
3. The extracted specification is validated and published with its document revision and applicability.
4. Layer 3 receives inverter temperature telemetry from Silver and checks its quality.
5. Analytics detects a persistent temperature increase beyond the recommended range, taking ambient temperature, load and operating mode into account.
6. The risk assessment records the measured time window, applicable specification ID/version, features, model version, severity and confidence.
7. Layer 4 retrieves the relevant manual section and Digital Passport details, then generates an explanation with citations to the source document.
8. Layer 5 applies policy: for example, notify an operator, increase monitoring frequency or create a maintenance incident.
9. The outcome and any subsequent confirmed maintenance finding are recorded to support auditing and future model evaluation.

### F.9 Events and contracts

The document workflow should use asynchronous events and be idempotent. Event names below are proposed examples; align them with the project's established event naming and envelope conventions before implementation.

- `technical_document.ingestion.requested`
- `technical_document.ingested`
- `technical_document.extraction.completed`
- `technical_specification.validation.requested`
- `technical_specification.approved`
- `technical_specification.superseded`
- `technical_document.processing.failed`

Events should carry the common platform metadata required by the constitution, including correlation and tenant context where applicable, document identity/version, source reference and processing status. Avoid putting full document contents or large extracted payloads on the message bus; publish references to stored artifacts.

### F.10 Non-functional and safety requirements

- Preserve original manuals and document revisions immutably.
- Track source provenance down to page/section for every published specification.
- Enforce access controls and respect source licensing and manufacturer terms.
- Scan uploaded/downloaded documents and validate file type and size before processing.
- Treat document content as untrusted input. Instructions found inside a manual must never override system, developer or application instructions.
- Protect against prompt injection in retrieved documents; RAG content is evidence, not executable instructions.
- Validate extracted units, numeric ranges and device applicability.
- Require review or authoritative verification for ambiguous, conflicting or safety-critical specifications.
- Do not let an unvalidated LLM extraction directly trigger operational actions.
- Make document extraction and indexing repeatable and idempotent.
- Record extractor/model version, processing timestamp, source checksum and validation history.
- Provide a way to reprocess documents when extraction logic or embedding models change.
- Ensure analytics can continue using the last approved specification version if document retrieval or the LLM is unavailable.
- Treat recommendations as decision support; operational actions must be governed by Layer 5 policies and appropriate human approval.

### F.11 Agent implementation guidance and acceptance criteria

Coding agents completing the AI Anomaly Detection application must preserve the separation between document knowledge, structured technical constraints, analytics and operational decisions.

The implementation is acceptable when:

1. An original manufacturer manual can be ingested and retained immutably with a checksum and source metadata.
2. The system can associate a document with a manufacturer and device model, or explicitly leave the association unresolved.
3. Text and tables can be extracted and indexed with document revision and page/section provenance.
4. Candidate technical specifications can be extracted into a versioned structured representation.
5. A specification cannot be consumed by Layer 3 as an approved limit until it passes the configured validation/approval process.
6. Layer 3 can resolve the applicable specification for a telemetry asset and evaluate measurements using compatible units and measurement semantics.
7. A temperature-risk result includes evidence, time window, severity, confidence, telemetry references, specification ID/version and analytics model/rule version.
8. Layer 4 can explain the result using retrieved manual passages and Digital Passport context, with document citations.
9. Layer 4 clearly distinguishes measured facts, manufacturer guidance and hypotheses.
10. Layer 5 remains responsible for deciding and orchestrating alerts, incidents and maintenance actions.
11. The workflow is observable, traceable, idempotent and resilient to extraction, indexing or LLM failures.
12. Tests cover unknown models, mismatched measurement locations, missing units, conflicting manual revisions, unvalidated specifications, stale telemetry and unavailable RAG/LLM services.

Do not implement the entire document/AI pipeline as part of the current Layer 2 telemetry-processing milestone. Layer 2 should continue to produce reliable canonical telemetry and quality information. Implement document ingestion and RAG as a dedicated capability, and integrate its approved structured outputs with Layer 3 through explicit contracts.
