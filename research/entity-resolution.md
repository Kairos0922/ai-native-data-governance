# Entity Resolution Method

## 1. Problem

The same real-world entity may appear in multiple applications with different identifiers, formats, names, and attributes. Conversely, similar identifiers or names may refer to different entities.

The objective is to create explainable and reversible cross-system identity mappings—not to merge records merely because they look similar.

## 2. Resolution stages

### Stage 1 — Deterministic matching
Use trusted global identifiers or authoritative cross-system mapping tables where their semantics and scope are known.

### Stage 2 — Rule-based matching
Use combinations of fields and domain rules, with explicit handling of missing values, normalization, and exceptions.

### Stage 3 — Candidate generation (blocking)
Reduce the comparison space using keys, prefixes, geographic or temporal constraints, phonetic/normalized values, or other suitable blocking features. Candidate generation should favor recall while controlling cost.

### Stage 4 — Probabilistic or AI-assisted assessment
Evaluate candidate pairs using multiple independent attributes and contextual evidence. Return a match probability/confidence, evidence, contradictions, and an abstain/needs-review outcome.

### Stage 5 — Decision and entity mapping
Apply policy thresholds and risk gates to classify candidate pairs as match, non-match, or unresolved. Maintain a global entity identifier only when supported by the evidence and decision policy.

### Stage 6 — Attribute conflict handling
Resolve attributes with field-specific survivorship policies. Possible factors include source authority, effective time, freshness, validation status, and business context. Do not blindly overwrite with the latest value.

## 3. Required evidence

For each candidate pair, retain:
- source system and source record identifiers;
- compared attributes and normalization applied;
- positive and negative match evidence;
- missing or contradictory attributes;
- method/model/rule version;
- confidence or score and its calibration status;
- final decision, decision maker, and timestamp;
- reason for abstention or manual review.

## 4. Global identity mapping

A conceptual mapping should connect:
- Global Entity ID;
- source system;
- source record ID;
- match decision and evidence;
- validity interval;
- mapping status;
- merge/split history.

The mapping layer should be separate from source records so identity decisions can be audited and revised.

## 5. Safety and reversibility

- Similarity is a candidate signal, not proof.
- Distinguish identifier formatting differences from identifier collisions or reuse.
- Prefer abstention over forced matching when evidence is insufficient.
- High-impact merges require review unless deterministic authority is established.
- Preserve source records and support unmerge/split or compensating actions.
- Validate both false merges and false splits against labeled examples.

## 6. POC validation

Build a human-reviewed reference set containing positive matches, hard non-matches, ambiguous cases, missing attributes, and conflicting attributes. Report precision, recall, false-merge rate, false-split rate, and abstention coverage. Thresholds must reflect the business cost of each error type.
