# POC Diagnostic Report Contract

## 1. Purpose

The report is the primary business output of the first POC. It must let a business or data owner understand what was checked, what failed, how serious the issue may be, and how to verify the evidence.

## 2. Report sections

### A. Executive summary
- inspection run ID and timestamp;
- requested tables and actual inspected scope;
- total user rules and built-in checks considered;
- executed, passed, violated, unresolved, skipped, and failed check counts;
- high-level issue summary;
- important limitations.

### B. Rule coverage and execution status
For every user rule and built-in check, show:
- rule ID and origin;
- original user wording where applicable;
- normalized interpretation;
- target table/fields and scope;
- precedence outcome (active, overridden, disabled, or conflict);
- execution status and reason;
- scan scope (full, partition-limited, sampled, or partial).

### C. Findings
Each finding should include:
- finding ID and linked rule IDs;
- issue category and affected table/fields;
- violation definition;
- observed violation count and rate;
- denominator and calculation scope;
- representative examples or secure evidence references;
- severity and impact rationale, when justified;
- observed facts versus inferred cause;
- confidence/limitations and recommended follow-up investigation.

### D. Unresolved and failed checks
List ambiguous rules, missing columns/context, unsupported expressions, user-rule conflicts, execution failures, timeouts, and incomplete scans. Never label an unexecuted rule as passed.

### E. Method and reproducibility
Include Skill/default-rule versions, normalized rule versions, generated query or job references, parameters, execution timestamps, engine information, and data snapshot/partition boundaries, subject to security policy.

## 3. Counting and sampling rules

- A violation rate must state its denominator.
- Exact counts must come from a complete defined scan or exact engine result.
- Sampled estimates must be labeled as estimates with sample size and method.
- Representative examples must not be presented as exhaustive evidence.
- Overlapping findings may be grouped, but each original rule-to-finding relationship must remain traceable.

## 4. Report language

Use precise statuses:
- **Violated:** executed check found one or more records/groups violating the rule.
- **Passed:** check completed over the declared scope and found no violations.
- **Unresolved:** rule meaning or required context is insufficient.
- **Not executed:** check could not run due to capability, permission, or policy limits.
- **Partial:** only part of the declared scope was checked.
- **Failed:** execution error prevented a valid result.

Do not turn anomaly signals into confirmed business violations without an applicable rule or validated expectation.
