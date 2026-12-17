# Business Requirements

## 1. Objective

Establish a repeatable governance method for improving large-scale, heterogeneous structured data so that downstream applications and AI Agents can consume it with measurable reliability.

## 2. Functional requirements

### BR-01 — Asset discovery
The process should inventory relevant data assets and collect available metadata, including schemas, columns, types, partitions, source systems, update times, keys, and known relationships.

### BR-02 — Data profiling
The process should characterize datasets and columns using scalable statistics, including null rate, distinct count, value patterns, min/max, distributions, duplicate indicators, and referential-integrity signals.

### BR-03 — Quality issue discovery
The process should identify candidate issues across structural, semantic, entity, relationship, and factual quality.

### BR-04 — Evidence-backed diagnosis
Each finding should include its scope, evidence, suspected cause, severity, confidence, affected assets, and uncertainty. Inferences must be distinguishable from observed facts.

### BR-05 — Semantic understanding
The process should support mapping physical fields to business concepts, including conditions, units, definitions, and transformation requirements.

### BR-06 — Entity resolution
The process should identify candidate records for the same real-world entity, explain matching evidence, expose conflicts, and support global identity mappings. Similarity alone must not be treated as proof.

### BR-07 — Remediation planning
Each proposed remediation should describe the target state, transformation or mapping, affected data, expected benefit, risk, reversibility, approval requirement, and validation plan.

### BR-08 — Controlled execution
Approved remediation should be executable through deterministic data-processing tools. Raw source data should remain preserved.

### BR-09 — Independent validation
The process should verify post-remediation quality independently of the component that proposed or executed the change.

### BR-10 — Traceability
The process should retain links among source assets, findings, decisions, rules, execution runs, validation results, and published governed outputs.

### BR-11 — Incremental governance
The method should be capable of rechecking changed or newly arrived data without requiring a full deep scan of the entire lake each time.

### BR-12 — Agent-consumption validation
Where feasible, the process should evaluate whether governed data improves the correctness and reliability of representative downstream Agent tasks.

## 3. Non-functional requirements

- **Scalability:** large scans and transformations must use distributed or database-native execution.
- **Safety:** preserve raw data; support approval gates for risky changes.
- **Explainability:** decisions must include evidence and rationale.
- **Auditability:** record rule/model/method versions and execution history.
- **Reversibility:** entity merges and other consequential changes must be undoable or compensatable.
- **Cost awareness:** reserve expensive AI reasoning for ambiguous, high-value cases.
- **Portability:** keep the methodology distinct from any one storage engine or cloud vendor until POC constraints are known.

## 4. Out of scope for the first POC

- Building a complete enterprise governance product or control plane.
- Replacing the existing data lake or ingestion architecture.
- Automatically changing upstream application schemas.
- Sending every source record to an LLM.
- Claiming universal entity resolution from identifier similarity.
- Building a full Agent-facing data marketplace or production MCP service before the governance method is validated.

## 5. Requirement status

These requirements are a working baseline derived from project discussions. They should be refined against the selected POC business domain, available data, access permissions, and execution environment.
