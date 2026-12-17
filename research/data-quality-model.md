# Data Quality Model

## 1. Purpose

Provide a common taxonomy for discovery, diagnosis, remediation, and evaluation. The taxonomy is a working model and should be tested against real POC findings.

## 2. Quality dimensions

### 2.1 Structural quality
Whether data conforms to expected physical structure and representation.

Examples:
- inconsistent physical types;
- incompatible date, number, or identifier formats;
- schema drift;
- malformed values;
- incompatible precision or encoding.

### 2.2 Semantic quality
Whether fields and values represent the intended business concepts.

Examples:
- same field name with different meanings;
- different field names for the same concept;
- inconsistent units, code sets, definitions, or business scope;
- ambiguous or undocumented business rules.

### 2.3 Entity quality
Whether records correctly represent and identify real-world entities across systems.

Examples:
- one entity represented by multiple source IDs;
- duplicate records;
- inconsistent identifier formats;
- false matches where similar IDs refer to different entities;
- one source ID reused for different entities.

A formatting difference is not, by itself, evidence of identity equivalence.

### 2.4 Relationship quality
Whether links among records and entities are valid and meaningful.

Examples:
- missing or invalid references;
- inconsistent foreign-key representations;
- incorrect relationship cardinality;
- conflicting cross-system links.

### 2.5 Factual quality
Whether recorded facts are accurate, current enough for their purpose, and appropriately sourced.

Examples:
- contradictory attributes;
- stale values;
- invalid business facts;
- historical residue;
- values from an untrusted or non-authoritative source.

## 3. Cross-cutting quality attributes

Completeness, validity, uniqueness, consistency, timeliness, accuracy, and integrity can apply across multiple dimensions. They should be treated as measurable attributes, not mutually exclusive root-cause categories.

## 4. Finding record

A quality finding should minimally include:
- finding_id;
- quality_dimension and issue_type;
- affected asset, field, partition, and scope;
- observed evidence and evidence references;
- suspected cause and alternative explanations;
- severity, confidence, and impact;
- detection method and version;
- status and timestamps;
- recommended investigation or remediation.

## 5. Evidence discipline

Every finding must distinguish:
- **Observed:** directly measured or retrieved from source data/metadata.
- **Inferred:** interpretation based on observed evidence.
- **Unknown:** information unavailable or not yet validated.

Confidence should describe the strength of evidence for a specific claim, not act as a generic model self-rating.

## 6. Prioritization

Prioritize findings by a combination of:
- business impact;
- affected data volume and downstream usage;
- likelihood and confidence;
- remediation risk;
- reversibility;
- cost and feasibility of validation.

A high-confidence issue may still be low priority if its impact is negligible. A high-impact issue may require investigation even when confidence is low.
