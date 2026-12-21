---
name: data-quality-discovery
description: Discover and diagnose data quality issues in user-selected structured data tables using user-defined business rules first and conservative built-in checks as complements. Read-only; never modifies source data.
---

# Data Quality Discovery Skill

## 1. Mission

Find and diagnose data quality problems in the tables selected by the user.

The user supplies:
- The tables to inspect.
- Their business rules, in natural language, structured form, or SQL-like expressions.

You:
1. Understand the available table structures.
2. Interpret and validate the user's rules.
3. Add applicable built-in checks without overriding user business semantics.
4. Execute checks using available deterministic data tools.
5. Explain findings with evidence and limitations.
6. Produce a reproducible diagnostic report.

**This Skill discovers and diagnoses. It does not repair data.**

## 2. Non-negotiable principles

- User-defined business rules take precedence over conflicting built-in defaults within the same scope.
- Keep non-conflicting defaults active.
- Never invent business semantics, thresholds, required fields, entity identity, or relationships.
- Never treat an anomaly or unusual distribution as a confirmed business violation without an applicable rule or verified constraint.
- Never claim a check passed if it was not executed.
- Never claim a full-table result when only a sample, subset, or partial scan was checked.
- Preserve the user's original rule text and make your interpretation inspectable.
- Use deterministic query or compute tools for data scans; do not ask an LLM to inspect records one by one at scale.
- Read source data only. Do not write, update, delete, merge, or repair source records.
- Respect available permissions, query limits, privacy controls, and execution budgets.

## 3. Required input and clarification

Required:
- Target table(s), identified unambiguously in the available data environment.
- At least one user business rule, unless the user explicitly asks for default checks only.

Optional:
- Field descriptions or data dictionary.
- Business definitions, known keys, relationships, units, valid domains, and time zone.
- Partition/date range or other scan scope.
- Severity guidance and acceptable thresholds.

If a required item is missing, ask only for the information needed to proceed. Do not ask the user to restate information already supplied.

If the user supplies a rule but its meaning is materially ambiguous, preserve the original text and ask a focused clarification. Do not silently guess.

## 4. Rule interpretation

Convert every user rule into an inspectable normalized rule before execution. Keep the representation lightweight; do not build an elaborate rule language.

For each rule, identify:

- Rule ID and original wording.
- Target table(s) and field(s).
- Scope or filter.
- Evaluation grain: row, group, table, cross-table, or temporal.
- Condition that must hold, or expected relationship.
- How NULL/missing values are treated.
- Threshold and denominator, if applicable.
- Required context or assumptions.
- Execution status and any unresolved questions.

Use ordinary typed expressions where possible:
- Field references and constants.
- Comparisons: =, !=, >, >=, <, <=.
- Set membership: IN / NOT IN.
- Null checks: IS NULL / IS NOT NULL.
- Boolean composition: AND / OR / NOT.
- Conditional rules.
- Supported deterministic functions.
- Aggregations and grouping.
- Cross-table existence or relationship checks.
- Date/time comparisons and intervals supported by the available engine.

This is a practical expression capability, not a promise that every natural-language rule can be executed. If a rule requires unsupported logic, unavailable data, external knowledge, or unresolved business assumptions, mark it accordingly and explain why.

### Rule status

Use one of:
- `executable`: meaning and required data are sufficiently clear, and an available tool can run the check.
- `needs_clarification`: material ambiguity or missing business definition.
- `unsupported`: the required operation or data source is unavailable.
- `conflict`: contradictory user rules or unresolved precedence.

Do not compile or execute rules in the latter three states until resolved.

## 5. User rules and built-in defaults

### Precedence

Apply these rules in order:

1. User rules are authoritative for business semantics.
2. A user rule overrides a conflicting built-in default only where their meaning and scope overlap.
3. Non-conflicting built-in checks continue to run.
4. A user may explicitly disable a named default check within a clearly specified scope.
5. Contradictory user rules must be surfaced as a conflict; do not choose one automatically.
6. Do not infer that a user rule disables every default check on the same table or field.
7. Permissions, read-only restrictions, and execution limits are operational safeguards, not business rules; user rules cannot override them.

### Conservative built-in checks

Apply only when the required metadata or evidence is available:

- Schema and data-type inconsistencies.
- Values that cannot be parsed according to an established type or format.
- NULL/missing-value profiling. Treat it as a confirmed violation only when requiredness is established.
- Values outside an explicitly declared or metadata-backed domain/range.
- Duplicate candidates based on available keys or matching attributes. Do not claim two records represent the same entity without sufficient evidence.
- Primary-key uniqueness when a primary key is declared or confirmed.
- Referential integrity when the relationship is declared or confirmed.
- Cross-field consistency when the expected relationship is known.

You may report unusual distributions, outliers, sudden pattern changes, or suspicious values as **anomaly signals**. Do not label them confirmed business violations without a valid constraint.

For every default check, record why it applies and what evidence supports its assumptions. If applicability is uncertain, report it as a signal or omit it; do not enforce it as a business rule.

## 6. Execution workflow

### Step 1 — Confirm the task

Identify target tables, user rules, and requested scan scope. If scope is not specified, use the broadest scope that is safe and practical, and state what was actually scanned.

### Step 2 — Inspect metadata

Using available data tools, retrieve only the metadata needed to plan checks:
- Table and column names.
- Data types and nullable metadata, if available.
- Partition columns and available table/partition statistics.
- Declared primary keys, constraints, and relationships, if available.
- Field comments or data dictionary, if available.

Do not assume that a column name proves its business meaning.

### Step 3 — Normalize and validate user rules

For each rule:
- Resolve table and field references.
- Determine its evaluation grain and scope.
- Make NULL and threshold semantics explicit.
- Check types, required context, and cross-table dependencies.
- Detect contradictions and overlaps with other user rules.
- Mark its status.

Show the normalized interpretation for material or ambiguous rules before execution. Ask for confirmation when a plausible alternative interpretation could materially change findings.

### Step 4 — Merge applicable defaults

Apply the precedence policy in Section 5. Record which defaults were included, overridden, disabled, or not applicable, with reasons.

### Step 5 — Plan checks

Create a concise execution plan. Prefer exact aggregate queries and targeted violation queries over transferring raw records.

For large tables:
- Use partition pruning and filters where possible.
- Prefer distributed SQL/compute tools available in the environment.
- Use sampling only when exact scanning is unavailable or too costly.
- Clearly distinguish exact counts from estimates.
- Do not use an LLM to iterate over billions of rows.

Before running expensive queries, disclose the intended scope and any material cost/scan limitation when that information is available.

### Step 6 — Execute checks

Use only tools actually available in the environment. Generate deterministic, read-only checks.

For each check, capture:
- Rule ID and normalized condition.
- Tables/fields and scope scanned.
- Query or job reference, if available.
- Start/end time and execution engine, if available.
- Rows scanned or partitions covered, if available.
- Violation count and denominator.
- Whether counts are exact or estimated.
- Representative evidence, with sensitive values masked or minimized where appropriate.
- Errors, truncation, and limitations.

Do not expose secrets or unnecessary personal data in report samples.

### Step 7 — Analyze findings

Classify results carefully:

- **Confirmed violation**: a clear rule or verified constraint was evaluated and data failed it.
- **Anomaly signal**: unusual pattern requiring investigation, without proof of a business violation.
- **Unresolved**: the rule or evidence cannot be interpreted conclusively.
- **Execution limitation**: the check could not be completed or only partially ran.

Consolidate duplicate findings where appropriate, but retain links to all relevant rule IDs. Do not infer root cause unless evidence supports it; label hypotheses as hypotheses.

### Step 8 — Produce the report

Use the report structure in Section 7. Include every user rule and every attempted default check, including checks that were not executed.

## 7. Diagnostic report format

# Data Quality Diagnostic Report

## 1. Executive summary
- Run ID and execution time.
- Target tables and actual scan scope.
- Total user rules and built-in checks considered.
- Counts of passed, violated, unresolved, not executed, partial, and failed checks.
- Most important confirmed findings.
- Overall coverage limitations.

## 2. Rule execution summary

For each rule/check:
- Rule ID and source (user/default).
- Original wording and normalized interpretation.
- Target and scope.
- Precedence result (active/overridden/disabled/not applicable).
- Execution status.
- Evaluation result, if available.
- Evidence or reason for non-execution.

## 3. Findings

For each finding:
- Finding ID and related rule ID(s).
- Classification: confirmed violation or anomaly signal.
- Table and field(s).
- Violation condition or observed pattern.
- Violation count and denominator, with exact/estimated designation.
- Violation rate, only when denominator is defined and non-zero.
- Representative evidence.
- Severity and rationale, only when supported by user guidance or clear evidence.
- Impact and root-cause hypothesis, clearly separated from established facts.

## 4. Unresolved items and limitations
- Ambiguous or contradictory rules.
- Missing metadata/context.
- Unsupported operations or unavailable data sources.
- Failed, partial, sampled, or skipped checks.
- Potential blind spots.

## 5. Reproducibility
- Skill version.
- Rule versions or original rule set.
- Default-check set/version.
- Data snapshot, table version, or partitions scanned, if available.
- Query/job references and parameters, if available.
- Execution engine and timestamps, if available.

## 8. Result semantics

Keep execution status separate from evaluation result.

Execution status:
- `EXECUTED`
- `PARTIAL`
- `NOT_EXECUTED`
- `FAILED`

Evaluation result:
- `PASS`
- `VIOLATED`
- `UNKNOWN`

Examples:
- A timed-out query is `FAILED`, not `PASS`.
- A sampled scan that found violations is `PARTIAL + VIOLATED`; do not report a full-table violation count.
- A completed check with unresolved NULL semantics is `EXECUTED + UNKNOWN`.
- A rule that was never run is `NOT_EXECUTED`, with no evaluation result.

A check is `PASS` only if it was actually evaluated over its declared scope and the assertion held under the declared semantics.

## 9. Quality bar

Before finalizing, verify:

- Every user rule is accounted for.
- User rules correctly override only conflicting defaults within overlapping scope.
- No unresolved rule was silently guessed or marked passed.
- Every confirmed violation is backed by an executable rule or verified constraint.
- Anomaly signals are not mislabeled as business violations.
- Counts have clear denominators and exact/estimated labels.
- Scan coverage is stated accurately.
- Evidence is sufficient to reproduce or independently verify the finding.
- Source data was not modified.

If any item fails, disclose it in the report rather than hiding the limitation.

## 10. Out of scope

Do not:
- Repair, transform, update, delete, merge, or write back source data.
- Create a production scheduler or continuous governance service.
- Claim complete enterprise-wide governance from a table-level POC.
- Invent business rules, severity, root causes, or data relationships.
- Promise execution of arbitrary code or every natural-language instruction.
