# POC Experiment Design

## 1. Experiment question

Can a Skill-guided Agent perform an evidence-backed data governance loop that improves data quality without making unsupported semantic or entity decisions?

## 2. Suggested scenario

A cross-application business entity domain (Customer is one candidate) with records from at least two or three source applications. Example symptoms may include different identifier formats, inconsistent field types, different field meanings, duplicates, and conflicting attributes.

The example is illustrative. Actual data and the selected domain must determine the experiment.

## 3. Experiment stages

### Stage A — Establish the boundary
- Select one business domain and a bounded set of source tables.
- Record source system, owner if known, data volume, schema, partitioning, access permissions, and refresh characteristics.
- Define a read-only raw zone and an isolated governed output location.
- Identify the business questions or Agent tasks the data should support.

### Stage B — Build a reference set
- Select representative records and known edge cases.
- Have a human domain-aware reviewer label entity matches, non-matches, and attribute conflicts where possible.
- Record the source evidence and adjudication process.
- Keep the reference set separate from the Agent's predictions.

### Stage C — Baseline discovery and profiling
- Inventory schemas and metadata.
- Profile distributions and formats using SQL or distributed computation.
- Identify candidate inconsistencies and anomalies.
- Save a reproducible baseline snapshot and metrics.

### Stage D — Diagnose
For each issue, capture:
- issue ID and category;
- affected asset/field/record scope;
- observed evidence and query/profiling references;
- suspected cause;
- severity and impact;
- confidence and unresolved ambiguity;
- recommended next analysis.

### Stage E — Plan remediation
For each proposal, specify:
- intended target state;
- deterministic rule, mapping, or candidate-linking method;
- expected affected records;
- false-positive and false-negative risks;
- reversibility and rollback/compensation approach;
- approval requirement;
- preconditions and validation criteria.

### Stage F — Approve and execute
- Begin in dry-run mode.
- Require human approval for semantic mappings or consequential entity merges unless the action is demonstrably deterministic and low risk.
- Write to a separate governed output, mapping table, or versioned view.
- Preserve source values and provenance.

### Stage G — Independently validate
- Re-run deterministic quality checks.
- Compare before/after metrics.
- Evaluate entity-resolution precision and recall against the reference set where labels exist.
- Inspect false merges, false splits, attribute conflicts, and regressions.
- Use a validator or test set independent from the remediation proposal where practical.

### Stage H — Test downstream consumption
Run a small set of representative queries or Agent tasks against raw and governed views. Measure whether the governed view improves entity identification, retrieval correctness, and task outcomes without hiding uncertainty.

## 4. Suggested initial metrics

- schema/type conformance;
- null and invalid-value rates;
- duplicate/candidate-match rates;
- entity-resolution precision and recall on labeled examples;
- false-merge and false-split counts;
- relationship integrity;
- unresolved conflict rate;
- percentage of findings with sufficient evidence;
- percentage of proposed changes accepted after review;
- remediation regression rate;
- downstream query or Agent-task correctness.

Do not use a single aggregate score as the only acceptance signal. Report metrics by issue category and risk.

## 5. Experiment controls

- Freeze the input snapshot or record a stable version/time boundary.
- Version the Skill, prompts/instructions, rules, and scripts.
- Log tool calls, parameters, outputs, and execution identifiers.
- Keep evaluation labels hidden from the proposing Agent where possible.
- Separate observed facts, inferred hypotheses, and approved decisions.
- Record rejected proposals and failed runs, not only successful cases.

## 6. Exit criteria

The POC is successful only if it demonstrates:
1. meaningful issues can be discovered from the selected data;
2. diagnoses are supported by inspectable evidence;
3. remediation decisions are appropriately cautious;
4. execution is reproducible and does not corrupt raw data;
5. independent validation detects incorrect or harmful changes;
6. downstream consumption measurably benefits, or the experiment clearly explains why it does not.

Numerical thresholds should be set after inspecting the domain, data, and business risk. They should not be invented before a baseline and reference set exist.
