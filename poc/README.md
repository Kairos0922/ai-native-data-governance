# First POC: Rule-Driven Data Discovery and Diagnosis Skill

## 1. Purpose

Validate whether an AI Data Governance Skill can find and diagnose data quality problems in user-selected tables against user-provided business rules, supplemented by built-in general-purpose default checks.

**First-POC boundary: discovery and diagnosis only.** No data repair, write-back, entity merge, or production governance platform.

## 2. User-facing flow

The user provides:
- target tables to inspect;
- business rules defining valid or invalid data.

The Skill:
1. resolves table metadata and available context;
2. interprets and normalizes user rules;
3. combines user rules with applicable defaults using explicit precedence;
4. identifies ambiguous, conflicting, or non-executable rules;
5. generates and runs deterministic checks through data tools;
6. analyzes results and consolidates overlapping findings;
7. produces an evidence-backed diagnostic report.

## 3. Rule precedence

- User rules are authoritative for business semantics and override conflicting defaults within the same scope.
- Non-conflicting defaults continue to run.
- A user rule may narrow, strengthen, weaken, replace, or explicitly disable a default check when its scope and intent are clear.
- Conflicts between user rules must be surfaced, not resolved by arbitrary model choice.
- Ambiguous or non-executable rules must be clarified or marked unresolved; the Skill must not silently invent business meaning.
- Safety controls, access permissions, and execution limits are separate from business rules and cannot be overridden by them.

## 4. Built-in default checks

The Skill should provide general checks such as:
- schema and type compatibility;
- malformed values and invalid casts;
- null/missing-value patterns when requiredness is known;
- basic range or domain anomalies only when metadata or explicit constraints support them;
- duplicate candidates, without claiming identity equivalence without evidence;
- key and referential-integrity checks when keys or relationships are known;
- cross-column consistency checks when the relationship is explicit.

Defaults must not invent domain-specific requirements. For example, NULL is not automatically a business error unless requiredness is established.

## 5. What “arbitrary business rules” means

The goal is not a fixed menu of rule templates. The Skill should support varied business logic through a defined rule contract. A rule must ultimately be expressible as a check with a target scope, condition, evaluation grain, NULL behavior, and violation definition, and must be executable using available data and tools.

Natural-language input can be accepted, but it must be translated into an inspectable normalized rule and validated before execution. If a rule cannot be grounded in available tables or has ambiguous semantics, it must be reported as unresolved rather than guessed.

## 6. POC deliverables

1. Versioned AI Data Governance Skill.
2. Rule contract and precedence policy.
3. Built-in default check library.
4. Test dataset with known violations and valid counterexamples.
5. Reproducible check definitions and execution records.
6. Diagnostic report with evidence, counts, examples, severity where justified, and limitations.
7. Evaluation report for rule interpretation and finding quality.

## 7. Open questions

Table access method, compute engine, rule input format, table sizes, permission model, severity policy, and initial business domain remain to be confirmed.
