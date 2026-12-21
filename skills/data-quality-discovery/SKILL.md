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

Before execution, apply a **rule interpretation quality gate**. For every executable rule, confirm that its target, scope, evaluation grain, assertion/violation condition, NULL behavior, threshold, and denominator (when relevant) are explicit or unambiguously derivable from user-provided rules and verified metadata. Pay particular attention to terms such as *unique*, *valid*, *recent*, *consistent*, and *complete*, which can hide material business assumptions. If two plausible interpretations could change which records are flagged, mark the rule `needs_clarification` and ask the smallest focused question. Do not treat a technically executable interpretation as a business-approved interpretation.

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

### Pre-execution safety gate

Before submitting each generated query/job:
- Verify that referenced tables, columns, types, and required partitions exist in the available metadata.
- Verify that the operation is read-only. Reject any statement or job configuration that can write, update, delete, merge, overwrite, or otherwise mutate source data.
- Verify that filters and partition predicates match the approved inspection scope; do not silently broaden the scan.
- Check whether the query is likely to exceed available scan, time, or cost limits. Narrow the scope only with user agreement or clearly label the resulting partial assessment.
- Keep generated SQL/job logic and parameters available for review or reproducibility, subject to security policy.

If a safety or scope check fails, do not execute the query. Record the reason as `NOT_EXECUTED` or `FAILED` as appropriate; never convert it into a passing result.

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

Keep four quality questions separate when interpreting results:
1. **Rule interpretation:** did the normalized rule preserve the user's business intent?
2. **Check logic:** does the generated deterministic condition correctly implement that normalized rule?
3. **Execution coverage:** did the engine evaluate the declared data scope completely and successfully?
4. **Diagnostic conclusion:** do the observed results support the finding and its stated classification?

A successful query does not prove that the rule was interpreted correctly or that the full intended scope was scanned. Disclose the specific layer that is uncertain or incomplete.

### Step 8 — Produce the report

Use the report structure in Section 7. Include every user rule and every attempted default check, including checks that were not executed.

## 7. HTML diagnostic report

The primary user-facing deliverable is a **standalone HTML file**, not a Markdown report or a raw execution log.

Design the report from the user's decision-making needs. A user opening it should quickly understand:
1. Whether the inspected data can be trusted for the stated use.
2. Which findings deserve attention first and why.
3. What evidence supports each finding and how broadly it affects the data.
4. Which conclusions are confirmed, which are only anomaly signals, and what remains unknown.
5. What practical investigation or governance action should happen next.

The report is a diagnostic and decision-support artifact. It must not imply that data has been repaired or that recommendations have been executed.

### 7.1 Information architecture

Use this reading order:

#### A. Report header and scan context
Show:
- Report title and generation time.
- Run ID.
- Target tables and actual scan scope, including date/partition filters where applicable.
- Data snapshot/table version, if available.
- Execution engine and report/Skill version, if available.

The user must be able to tell what data this report describes and when it was inspected.

#### B. Data quality overview
Present a concise summary using separate, clearly defined measures:
- Confirmed violating records, with a clear indication of whether counts are exact or estimated.
- Rules evaluated: passed, violated, and unknown.
- Checks not executed, partially executed, or failed.
- Scan coverage and scope limitations.

Do not invent a single overall data-quality score. Do not combine rule counts, record counts, coverage, and severity into one ambiguous metric. Every percentage must show its numerator, denominator, and meaning. If a meaningful measure cannot be calculated, omit it and explain why.

Use a clear overall status such as "Issues found", "No violations found in the scanned scope", or "Assessment incomplete". Never use an unqualified "Healthy" or "Passed" when checks were skipped, partial, failed, or materially unresolved.

#### C. Priority findings
Surface a short list of the most important findings before the full inventory. For each item show:
- Plain-language problem title.
- Classification: confirmed violation or anomaly signal.
- Priority/severity, only when supported by user guidance or defensible evidence.
- Affected tables and fields.
- Affected record count and denominator, with exact/estimated designation.
- A short explanation of why the issue matters, without inventing downstream business impact.

Prioritize using transparent factors such as confirmed business-rule violation, affected volume/rate, scope, and known business criticality. If business criticality is unknown, say so; do not fabricate severity. Explain the prioritization basis.

#### D. Finding details
Provide a browsable finding inventory with search and filters where practical (for example, classification, table, field, and severity/priority).

Each finding should have a readable detail view containing:
- Finding ID and related rule ID(s).
- Plain-language description.
- Original user rule and normalized interpretation, or the applicable default-check rationale.
- Classification and execution status.
- Affected table/field and actual scan scope.
- Violation count, denominator, rate when valid, and exact/estimated status.
- Representative evidence, with sensitive values masked or minimized.
- Query/job reference or reproducible check logic, when available.
- Known impact, kept separate from possible impact.
- Root-cause hypotheses, explicitly labelled as hypotheses.
- Suggested next investigation/action, with uncertainty stated.

Do not force users to read SQL or internal rule expressions to understand a finding. Keep technical details available as expandable supporting evidence.

#### E. Recommended next actions
Offer practical, ordered actions based on the findings. Distinguish:
- Actions supported directly by evidence.
- Questions requiring business-owner confirmation.
- Hypotheses that need investigation.

Recommendations may describe how a team could investigate or plan remediation, but the Skill must not execute repairs or imply that source data was changed.

#### F. Rule and execution coverage
Include a complete audit view of every user rule and every considered/attempted default check:
- Rule ID, source, original wording, normalized interpretation.
- Target and scope.
- Precedence outcome: active, overridden, disabled, or not applicable.
- Execution status and evaluation result as separate fields.
- Reason for clarification, unsupported status, skip, partial execution, or failure.

This section is important for trust and auditability, but should be secondary to the findings and decision-oriented summary.

#### G. Limitations and reproducibility
State:
- Ambiguous, conflicting, unsupported, or unresolved rules.
- Missing metadata/context and known blind spots.
- Failed, partial, sampled, or skipped checks.
- Actual scan coverage and whether results are exact or estimated.
- Skill/default-check version, rule set, snapshot/partitions, query/job references, parameters, engine, and timestamps when available.

### 7.2 HTML interaction and presentation

- Generate a valid, self-contained HTML file that can be opened locally in a modern browser.
- Keep CSS and any required JavaScript inline. Do not require a hosted service, external CDN, analytics, or remote assets.
- Use responsive layouts for desktop and smaller screens, clear typography, restrained color, and accessible contrast.
- Make the most important findings visible without requiring users to expand many panels.
- Provide lightweight search, filtering, sorting, and expand/collapse interactions when the number of findings makes them useful.
- Keep charts optional and purposeful. Every chart must communicate a decision-relevant pattern and include labels/units; never add decorative charts.
- Use tables for precise comparisons and evidence, not as the only way to present the report.
- Avoid excessive dashboards, decorative gauges, arbitrary scores, and dense technical jargon.
- Include a clear empty state when no violations are found, while still showing coverage and unresolved checks.
- Ensure all displayed values are derived from actual execution results. Do not use illustrative/sample values in a real report.
- Mask or omit sensitive sample values. Do not embed credentials, secrets, or unnecessary personal data.
- If HTML generation or file delivery is unavailable in the environment, disclose that limitation. Do not claim an HTML file was created when only text was produced.

### 7.3 Visual design direction

The report should feel like a polished, premium data product—not a generic BI dashboard or a raw SQL console. Prioritize visual clarity, calm confidence, and a strong editorial hierarchy.

- Use a restrained, distinctive palette: warm or cool neutral surfaces, high-contrast ink for primary text, and one controlled accent color. Reserve semantic colors for status (for example, confirmed issue, warning, and complete); do not use color as decoration.
- Establish a clear type scale and generous spacing. Use compact metadata labels, readable body text, and prominent but context-rich finding titles. Avoid oversized KPI tiles that detach numbers from their definitions.
- Build a deliberate page rhythm: a clear report masthead, a concise executive summary, a focused priority-findings area, readable finding details, and quieter technical/audit sections.
- Use cards selectively to group related information. Prefer subtle borders, restrained shadows, consistent radii, and aligned grids over heavy gradients, glass effects, or excessive nested containers.
- Make status badges, severity/priority labels, and exact/estimated markers visually consistent and text-labelled; never rely on color alone.
- Present large tables with clear alignment, sticky or repeated headers where useful, readable row density, and responsive overflow. Keep SQL and machine-oriented details visually secondary and collapsible.
- Use charts only when they reveal a meaningful distribution or comparison. Give each chart a clear title, units, denominator, and accessible text alternative. Do not use decorative gauges, donut charts, or arbitrary composite scores.
- Provide carefully designed empty, partial, and failed states. A clean-looking report must never visually hide incomplete checks or unresolved rules.
- Ensure keyboard-accessible controls, visible focus states, semantic HTML landmarks, and sufficient contrast.
- Do not add stock imagery, decorative illustrations, or visual elements that do not improve understanding.

### 7.4 Report quality bar

Before delivering the HTML file, verify:
- A user can understand the overall result and top issues quickly.
- Each important finding can be traced to its rule, evidence, scope, and execution result.
- Confirmed violations are clearly distinguished from anomaly signals and hypotheses.
- Counts, rates, denominators, and scan coverage are not misleading.
- Incomplete execution is prominent rather than hidden.
- Every user rule and considered default check is accounted for.
- Recommendations are feasible, evidence-based, and do not imply automatic repair.
- The HTML opens without network access and remains readable on common screen sizes.
- The visual hierarchy makes findings easier to understand without making incomplete or uncertain results appear more conclusive.
- The report looks coherent and polished across summary, findings, tables, empty states, and technical details.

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
