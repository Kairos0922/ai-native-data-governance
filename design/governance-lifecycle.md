# Governance Lifecycle and Decision Controls

## 1. Lifecycle

**Discover → Diagnose → Plan → Approve → Execute → Evaluate → Publish → Learn**

### Discover
Inventory assets, collect metadata, profile data, and generate candidate findings.

### Diagnose
Confirm issue evidence, classify the quality dimension, estimate scope and impact, and distinguish facts from hypotheses.

### Plan
Define target state, proposed rule or transformation, expected outcome, risks, reversibility, and validation criteria.

### Approve
Apply policy gates based on confidence, impact, reversibility, and business risk. Approval is not determined by confidence alone.

### Execute
Run approved deterministic operations in an isolated governed output. Record parameters, code/rule versions, and execution identifiers.

### Evaluate
Independently test the output, compare baseline metrics, and inspect regressions and error cases.

### Publish
Make validated governed data available with quality status, provenance, and known limitations.

### Learn
Capture reviewer decisions, false positives/negatives, execution failures, and validation findings to improve rules and methodology.

## 2. Suggested lifecycle states

- Discovered
- Diagnosed
- Proposed
- Pending Approval
- Approved
- Executing
- Validating
- Published
- Rejected
- Failed

Rejected and failed items should retain reasons and evidence.

## 3. Automation policy

| Operation class | Default control |
|---|---|
| Lossless formatting normalization with clear semantics | May be automated with validation |
| Explicit, safe type conversion | May be automated when loss and overflow are checked |
| Deterministic duplicate handling under an agreed key policy | Controlled automation |
| Semantic field mapping | AI proposal; review before becoming authoritative |
| High-confidence entity candidate linking | Policy-based automation with sampling and reversibility |
| Entity merge with meaningful downstream impact | Human approval by default |
| Conflicting business facts | Apply an approved source/survivorship policy; otherwise review |
| Relationship repair | Automate only with deterministic supporting evidence |

## 4. Risk dimensions

Assess:
- confidence and evidence quality;
- affected records and downstream consumers;
- business criticality;
- reversibility;
- potential loss of information;
- ability to validate independently;
- operational cost and blast radius.

A high-confidence but irreversible, high-impact change may still require approval.

## 5. Minimum audit record

Record the finding, evidence, proposal, policy/rule version, approval and reviewer, execution parameters, output location/version, validation result, and rollback/compensation reference.
