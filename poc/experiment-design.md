# POC Experiment Design: Rule-Driven Discovery and Diagnosis

## 1. Experiment question

Given user-selected tables and user-defined business rules, can a Skill-guided Agent translate those rules into executable checks, discover violations, and produce a reproducible evidence-backed diagnostic report—while adding useful default checks without overriding the user's business intent?

## 2. Inputs

Required:
- target table identifiers;
- user-provided business rules;
- read access to table metadata and data.

Helpful but optional:
- business definitions and terminology;
- key and relationship declarations;
- column descriptions and data dictionaries;
- expected data volume and freshness;
- severity or business-impact guidance.

Missing optional context must reduce certainty or narrow checks, not be fabricated.

## 3. Experiment stages

### Stage A — Resolve inspection scope
Verify table existence and read access. Retrieve schema, column types, partitions, comments, statistics, and available key/relationship metadata. Record the snapshot or time boundary and any access limitations.

### Stage B — Interpret user rules
Preserve original wording. Identify target tables/fields, scope, evaluation grain, condition, NULL behavior, required context, and violation definition. Normalize the rule into an inspectable representation. Mark ambiguous, contradictory, or unsupported rules unresolved rather than guessing.

### Stage C — Resolve precedence
Match user rules to defaults by semantic intent and overlapping scope. User rules override conflicting defaults in that scope. Non-conflicting defaults remain active. Explicit user exclusions can disable a default only within the stated scope. Conflicts between user rules require clarification. Safety and access controls remain outside business-rule precedence.

### Stage D — Build check plan
Compile executable rules into deterministic queries or jobs. Estimate scan scope and cost, use partition pruning where possible, and label samples as samples. Do not send large volumes of records to an LLM for row-by-row inspection.

### Stage E — Execute checks
Run read-only queries or isolated analysis jobs. Record rule versions, generated check/query, parameters, execution time, scan scope, and status. Distinguish complete, partial, sampled, skipped, and failed checks.

### Stage F — Analyze and consolidate
Calculate counts and rates with explicit denominators. Capture representative examples and evidence references. Group overlapping findings without losing rule traceability. Separate observed violations from inferred causes and anomaly signals.

### Stage G — Generate diagnostic report
Summarize inspection scope, rule coverage, precedence outcomes, execution completeness, findings, evidence, unresolved rules, and limitations. Do not prescribe or execute repairs in this POC.

## 4. Rule categories to test

Include:
- row-level predicates;
- conditional requiredness;
- cross-column constraints;
- aggregate constraints such as uniqueness or thresholds;
- cross-table constraints;
- temporal constraints;
- business-specific rules expressed in natural language or structured form.

Test valid and invalid examples, boundary cases, NULL behavior, malformed values, contradictory rules, and rules requiring unavailable context. Include ambiguous terms such as uniqueness, validity, recency, and completeness; verify that the Skill asks for clarification instead of silently choosing a business interpretation. Include query-safety cases that attempt or imply source mutation, reference missing columns, or exceed the approved scan scope; verify that unsafe checks are not executed.

## 5. Evaluation dimensions

- rule interpretation accuracy, including correct clarification of materially ambiguous business terms;
- pre-execution safety and scope validation for generated queries/jobs;
- correctness of generated check logic relative to the normalized rule;
- rule executability and correct handling of ambiguity;
- finding precision and recall;
- count accuracy against independent reference calculations;
- evidence completeness and reproducibility;
- precedence correctness;
- execution reliability and truthful reporting of partial scans;
- cost and latency.

## 6. Experiment controls

Freeze or version the input data snapshot. Version the Skill, defaults, user rules, and generated checks. Maintain known-valid and known-invalid reference cases. Keep expected outcomes independent from the Agent. Log generated queries/jobs and execution metadata. Record unresolved, rejected, skipped, and failed rules.

## 7. Exit criteria

The POC should demonstrate that:
1. user rules are interpreted faithfully;
2. conflicting defaults are overridden and non-conflicting defaults remain active;
3. executable checks run reproducibly and safely;
4. findings have defensible precision, recall, and count accuracy;
5. evidence is sufficient for a reviewer to verify the report;
6. ambiguity, unsupported logic, and incomplete scans are disclosed honestly;
7. generated checks are verified as read-only and constrained to the approved scope;
8. the HTML report is visually coherent, accessible, readable on desktop and narrow screens, and does not make uncertain or incomplete results appear conclusive.

Set numeric thresholds after building representative reference cases and understanding the cost of false positives and false negatives.
