# AI Anomaly Detection Platform — Project Overview

## 1. Project vision

The objective is to build an **AI-powered anomaly detection and operational intelligence platform for renewable energy and IoT assets**.

The platform should do more than identify abnormal values in telemetry. It should understand the context behind anomalies, identify potential causes, anticipate failures and, where possible, initiate corrective actions automatically.

The central idea is to combine:

- Historical and real-time telemetry data.
- Automated data-quality monitoring.
- Statistical and machine-learning anomaly detection.
- Technical documentation and asset-specific knowledge.
- Automated ingestion recovery and operational decision-making.

The system should progressively evolve from reactive monitoring into a proactive platform capable of identifying problems, explaining them and recommending or initiating remediation.

### Main business objectives

1. **Detect telemetry anomalies**
   - Identify unusual spikes, drops, abnormal patterns and deviations in renewable energy and IoT signals.

2. **Detect data gaps and recover missing data**
   - Identify incomplete datasets, distinguish normal reporting delays from critical interruptions, and automatically schedule re-ingestion when necessary.

3. **Predict device downtime**
   - Identify degradation patterns, abnormal operating conditions and potential equipment failures before they happen.

4. **Explain anomalies using AI**
   - Combine telemetry anomalies with manufacturer manuals, asset documentation and Digital Passport information to identify possible root causes and suggest remediation.

## 2. Initial use cases

### A. Telemetry anomaly detection

Detect abnormal behavior in signals from solar and wind installations, transformers and other connected equipment.

Examples:
- Sudden voltage or temperature spikes.
- Abnormal pressure readings.
- Unexpected changes in power generation.
- Deviation from historical operating patterns.

Potential AI approaches:
- Statistical thresholds and Z-score detection.
- Isolation Forest.
- LSTM Autoencoders.
- Contextual anomaly detection using weather, operating conditions and historical patterns.

### B. Data gaps and intelligent ingestion recovery

External APIs and telemetry providers can have:
- Missing time intervals.
- Delayed data.
- API failures.
- Incomplete historical datasets.
- Corrupted responses.

The platform should detect these conditions and decide whether to wait, retry, re-ingest or escalate.

Example:

A wind farm normally reports telemetry every five minutes. The system detects a 20-minute gap.

1. Processing identifies the missing interval.
2. Quality assessment determines whether the gap is expected or abnormal.
3. Decision Engine evaluates whether re-ingestion is necessary.
4. An event is sent to the ingestion service requesting recovery of the missing time window.
5. The ingestion service retrieves the missing data.
6. The new dataset is processed and the original gap is reassessed.

### C. Predictive maintenance

Predict equipment failures before they cause operational downtime.

Examples:
- Increasing inverter temperatures.
- Abnormal voltage patterns.
- Increasing communication errors.
- Repeated connection drops.
- Degradation in equipment performance.

Potential outputs:
- Failure probability over the next 24/48 hours.
- Remaining Useful Life (RUL).
- Anomaly severity.
- Recommended maintenance action.

### D. AI-assisted root-cause analysis

This is where RAG (Retrieval-Augmented Generation) becomes important.

The platform should combine:
- Detected anomaly.
- Historical telemetry.
- Asset Digital Passport.
- Manufacturer technical manuals.
- Maintenance documentation.
- Operational context.

An LLM can then explain possible causes, reference supporting documentation and recommend diagnostic steps.

For example, an unusual transformer temperature increase could be correlated with operating conditions and manufacturer guidance to identify possible causes.

## 3. Data sources

The initial experimentation focuses on renewable energy telemetry.

| Source | Purpose |
|---|---|
| NREL PVDAQ | Historical photovoltaic performance data |
| PVOutput.org | Solar generation and monitoring data |
| OpenEI | Energy-related datasets and contextual information |
| Weather APIs | Environmental context for anomaly detection |
| Grid/market APIs | External operational context |
| Technical manuals | Equipment specifications and troubleshooting knowledge |
| Digital Passport | Asset-specific metadata and configuration |

PVDAQ and PVOutput are initial operational data sources. Additional specialized datasets may be acquired later for offline experimentation and model benchmarking. Transformer-specific DGA and thermal datasets remain an area where additional data acquisition is needed.

## 4. Overall architecture

The platform follows a modular, event-driven architecture, with a Medallion Data Lake at its center.

The architecture separates ingestion, data processing, anomaly detection, AI reasoning and operational decision-making.

```text
EXTERNAL DATA SOURCES
PVDAQ | PVOutput | IoT telemetry | Weather | Grid APIs | Technical manuals
                              |
                              v
LAYER 1 — INGESTION
Python Azure Functions / API connectors
- Download datasets
- Capture source metadata
- Persist raw files
- Publish events
                              |
                              v
LAYER 2 — DATA PROCESSING
.NET 10 Azure Functions
- Parse, normalize and validate
- Deduplicate and assess quality
- Detect missing intervals
- Bronze -> Silver
                              |
                              v
LAYER 3 — AI / ML ANALYTICS
- Telemetry anomaly detection
- Gap classification
- Feature engineering
- Predictive maintenance
                              |
                              v
LAYER 4 — CONTEXT & AI REASONING
RAG + LLM
- Asset documentation
- Technical manuals
- Historical incidents
- Operating context
                              |
                              v
LAYER 5 — DECISION & ORCHESTRATION
- Evaluate ML outputs and business rules
- Persist decisions
- Initiate recovery or maintenance workflows

FEEDBACK LOOP:
Recovery requests -> Ingestion -> Bronze -> Processing -> Reassessment
```

The five layers are logical responsibilities. They do not necessarily require five independent applications or deployments.

## 5. Data Lake — Medallion architecture

The Data Lake is the foundation of the platform. It stores the historical evidence needed for anomaly detection, model training, auditing and replay.

| Layer | Responsibility | Format |
|---|---|---|
| Bronze | Immutable raw datasets and ingestion metadata | Original CSV/JSON |
| Silver | Canonical, validated and enriched telemetry | Parquet |
| Gold | Anomaly results, decisions, predictions and operational outputs | Parquet/Delta or other appropriate stores |

### Bronze — Raw data

- Store datasets exactly as received.
- Preserve original source structure.
- Create lightweight `metadata.json` for each ingested file.
- Never overwrite historical versions.
- Support replay and reprocessing.

The ingestion function owns only descriptive metadata that it knows at capture time, such as source, dataset identity, ingestion timestamp, file name, size, checksum and trigger information. It should not perform deep quality analysis.

### Silver — Operational and ML-ready data

Three logical subdivisions:

1. **Silver Core:** canonical telemetry, normalized units, UTC timestamps, deduplication and validated records.
2. **Silver Quality:** completeness, freshness, missing intervals, validation errors and quality scores.
3. **Silver Features:** engineered features for anomaly detection, gap classification and predictive maintenance.

### Gold — Intelligence and decisions

Contains:
- Gap classifications and recovery decisions.
- Anomaly detection results.
- Imputed data, explicitly marked as estimated.
- Device failure probabilities and RUL predictions.
- Recommended actions and incident references.
- Operational KPIs such as MTTD and MTTR.

Gold stores the outcomes of intelligence and operational decisions; the Decision Engine itself is an application/service, not a storage layer.

## 6. Data Gap Detection and Recovery

Gap detection is a first-class capability, rather than just another data-quality validation.

**Where does gap detection happen?**

Layer 2, during Bronze-to-Silver processing.

The processing function has structured telemetry and can compare actual timestamps against expected reporting frequency.

### Gap detection and recovery workflow

1. **Dataset arrives in Bronze**
   - Raw CSV and ingestion metadata are stored.

2. **Processing evaluates data**
   - Parses the dataset and checks expected versus actual timestamps.

3. **Silver Quality records the gap**
   - Stores missing start/end timestamps, duration, expected frequency and quality indicators.

4. **Decision Engine evaluates the gap**
   - Determines whether to wait, ignore, impute, retry or escalate.

5. **Recovery event is published**
   - `dataset.rerun.requested` is sent to the ingestion service with the missing time window.

6. **Ingestion retrieves missing data**
   - Downloads the requested historical window and stores a new immutable Bronze version.

7. **Processing runs again**
   - Silver is updated and the original gap is reassessed.

The responsibilities remain separate:
- Processing detects the gap.
- Decision Engine decides whether recovery is necessary.
- Ingestion executes the recovery.
- Processing verifies whether recovery succeeded.

This also makes it possible to introduce adaptive policies later, using historical ingestion behavior and ML confidence instead of relying exclusively on fixed retry thresholds.

## 7. AI/ML architecture

AI should be introduced progressively rather than making every processing operation dependent on an ML model.

| Capability | Initial approach | Future evolution |
|---|---|---|
| Telemetry anomalies | Statistical thresholds, Z-score | Isolation Forest, LSTM Autoencoder |
| Data gaps | Expected frequency and deterministic validation | Context-aware gap classifier |
| Data imputation | Linear interpolation | Model-based estimation |
| Predictive maintenance | Historical trend analysis | Failure probability and RUL models |
| Root-cause analysis | Rules and historical correlations | RAG + LLM reasoning |

A key principle is that deterministic validation remains responsible for establishing facts, while ML helps interpret patterns and uncertainty.

For example, a missing five-minute interval is a measurable fact. Whether it is a normal reporting delay or a critical outage is a contextual classification problem.

## 8. Technology stack

The following represents the proposed stack and previously discussed implementation choices, not a claim that every component has already been implemented.

| Component | Technology |
|---|---|
| Ingestion | Python Azure Functions |
| Processing | .NET 10 Azure Functions |
| Messaging | Azure Service Bus / Event Grid |
| Cloud storage | Azure Data Lake Storage Gen2 |
| Local storage simulation | Azurite |
| Data processing / analytics | Apache Spark, Python |
| Future analytics platform | Microsoft Fabric |
| ML inference | ONNX Runtime / Azure ML |
| RAG | Azure AI Search or pgvector |
| LLM integration | Semantic Kernel (.NET) |
| Orchestration | Durable Functions |
| Metadata / control plane | PostgreSQL |
| Observability | OpenTelemetry / Application Insights |

The design should remain cloud-portable, allowing local development with Docker and Azurite while maintaining compatibility with Azure services.

## 9. Development approach — Spec-Driven Development

The project uses **GitHub Spec Kit and Spec-Driven Development (SDD)** to structure implementation.

The intention is to define functional requirements and architectural constraints before delegating implementation to coding agents.

The development cycle:

1. `/constitution` — establish architectural principles and technology constraints.
2. `/specify` — define the feature requirements and acceptance criteria.
3. `/plan` — define technical implementation and architecture.
4. `/tasks` — generate implementation tasks.
5. `/implement` — execute development and validate against the spec.

Previously established architectural principles include:

- Clean Architecture, DDD and CQRS where appropriate.
- Event-driven communication between services.
- Managed Identity for Azure authentication.
- OpenTelemetry for observability.
- Idempotent processing and recovery.
- Explicit tenant, correlation and mapping metadata.
- No synchronous cross-domain dependencies.

### Current implementation focus

The immediate priority is **Layer 2 — .NET Processing Function**.

Its first specification should cover:

- Consumption of `dataset.available` events.
- Reading raw datasets from Bronze.
- CSV parsing and schema validation.
- Canonical telemetry normalization.
- Parquet generation in Silver Core.
- Data-quality assessment.
- Time-series gap detection.
- Silver Quality generation.
- Publishing `dataset.processed` and gap-related events.
- Idempotency, retries and observability.

ML inference and predictive maintenance should be introduced as subsequent capabilities, rather than making the initial processing function overly complex.

## 10. Current development roadmap

1. **Foundation — Local Data Platform**
   - Docker-based environment, Azurite, ingestion service, .NET processing service, messaging and Spark/Jupyter.
   - Architecture defined.

2. **Layer 2 — Processing Function**
   - Current priority.
   - Finalize the spec, implement Bronze-to-Silver processing, quality assessment and gap detection.

3. **Metadata-driven ingestion recovery**
   - Introduce recovery policies, missing-window requests, retry scheduling and ingestion feedback loops.

4. **Anomaly detection models**
   - Build the first statistical and ML models using historical telemetry and Silver Features.

5. **AI reasoning and RAG**
   - Integrate asset Digital Passport, manufacturer manuals and anomaly explanations.

6. **Predictive maintenance**
   - Introduce failure prediction, device risk scoring and maintenance recommendations.

## 11. Important architectural principles to preserve

1. **Ingestion should remain lightweight.** Its responsibility is retrieving and persisting raw data, capturing basic metadata and publishing events.

2. **Bronze is immutable.** Never lose the original source data. Every ingestion or recovery attempt must be traceable.

3. **Silver is the operational truth.** All downstream anomaly detection and ML models should consume standardized, validated data.

4. **Quality assessment must be independent of AI.** Basic validation and gap detection should work even if ML services are unavailable.

5. **Recovery must be event-driven.** Processing should not directly call external APIs to recover missing data.

6. **AI decisions must be explainable and auditable.** Persist model version, confidence, input references and recommended actions.

7. **Build feedback loops.** Successful and unsuccessful recovery attempts should become historical evidence for improving future decisions.

## 12. Project reference diagram

```text
EXTERNAL SOURCES
       |
       v
 INGESTION
       |
       v
    BRONZE  <-------------------------+
       |                              |
       v                              |
    SILVER                             |
       |                              |
       v                              |
    AI / ML                            |
       |                              |
       v                              |
  RAG / REASONING                      |
       |                              |
       v                              |
 DECISION ENGINE                       |
       |                              |
       +---- recovery request --------+
       |
       +---- maintenance action
       |
       +---- alert / explanation
```

The overall mental model:

| Component | Core question |
|---|---|
| Ingestion | What data can we retrieve? |
| Bronze | What did the source actually send? |
| Silver | What data do we trust and what is missing? |
| AI/ML | What is abnormal and what might happen next? |
| RAG | Why might it be happening? |
| Decision Engine | What should we do about it? |
| Orchestration | How do we execute and verify the action? |

---

## Next development milestone

Complete Layer 2 before introducing sophisticated AI models. A reliable, replayable data platform with good quality metrics and gap detection will be the foundation for everything else.

## Architectural references

- [Microsoft Fabric — Medallion Lakehouse Architecture](https://learn.microsoft.com/en-us/fabric/onelake/onelake-medallion-lakehouse-architecture)
- [Azure Databricks — Medallion Architecture](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion)
- [Azure Architecture Center — Data Lakes](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/data-lake)

---

*This summary consolidates the AI Anomaly Detection discussions and the subsequent Bronze/Silver/Gold and processing-layer decisions. It distinguishes the intended architecture from capabilities that are still planned.*

## 13. Manufacturer Technical Documentation and Device Failure Risk

### 13.1 Objective

The platform must use manufacturer technical documentation to understand the operating limits, environmental constraints, alarms and failure-related conditions of each supported device model.

A key use case is identifying equipment that may be at increased risk of failure because it is operating outside its recommended conditions. For example, an inverter may show persistently elevated internal temperature, a rising temperature trend or repeated thermal alarms.

Manufacturer manuals provide the technical context needed to interpret telemetry correctly. A temperature value that is normal for one device model may be abnormal for another.

This capability must support two complementary outcomes:

1. **Machine-readable technical constraints for analytics:** validated operating limits and device specifications that Layer 3 can consume directly.
2. **Document-grounded explanations:** original manuals and relevant passages that Layer 4 can retrieve to explain anomalies and support troubleshooting.

### 13.2 Layer ownership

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

### 13.3 Document ingestion and knowledge preparation workflow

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

### 13.4 Storage and data organization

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

### 13.5 Structured technical specification model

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

### 13.6 Layer 3 — Using technical specifications for anomaly detection and risk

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

### 13.7 Layer 4 — RAG explanation and evidence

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

### 13.8 Example end-to-end scenario: inverter overheating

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

### 13.9 Events and contracts

The document workflow should use asynchronous events and be idempotent. Event names below are proposed examples; align them with the project's established event naming and envelope conventions before implementation.

- `technical_document.ingestion.requested`
- `technical_document.ingested`
- `technical_document.extraction.completed`
- `technical_specification.validation.requested`
- `technical_specification.approved`
- `technical_specification.superseded`
- `technical_document.processing.failed`

Events should carry the common platform metadata required by the constitution, including correlation and tenant context where applicable, document identity/version, source reference and processing status. Avoid putting full document contents or large extracted payloads on the message bus; publish references to stored artifacts.

### 13.10 Non-functional and safety requirements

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

### 13.11 Agent implementation guidance and acceptance criteria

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

## 14. Updated development roadmap

The manufacturer-document capability expands the existing roadmap as follows:

1. **Foundation — Local Data Platform:** Docker, Azurite, messaging, ingestion and processing services.
2. **Layer 2 — Processing Function:** Bronze-to-Silver telemetry processing, quality assessment and gap detection.
3. **Metadata-driven ingestion recovery:** missing-window requests, retry scheduling and feedback loops.
4. **Technical-document knowledge pipeline:** manual ingestion, immutable document storage, extraction, provenance, specification catalog and knowledge indexing.
5. **Anomaly detection models:** statistical and ML models consuming Silver telemetry, features and approved device specifications.
6. **AI reasoning and RAG:** evidence-grounded explanations using manuals, Digital Passport and historical incidents.
7. **Predictive maintenance and decision automation:** failure-risk estimation, maintenance recommendations and controlled orchestration.

The document pipeline, structured specification catalog and RAG capabilities may be developed incrementally. The key architectural dependency is that Layer 3 must consume validated, versioned technical specifications, while Layer 4 retains and retrieves the source evidence used to derive them.
