# Business Requirements

## 1. Overall project objective

Establish a repeatable governance method for improving large-scale, heterogeneous structured data so downstream applications and AI Agents can consume it reliably.

## 2. First POC objective

A user selects tables and supplies business rules. The Skill discovers violations in those tables and produces an evidence-backed diagnostic report. The Skill also runs applicable built-in default checks.

User-defined business rules have the highest business-rule priority and override conflicting defaults within the same scope. Non-conflicting defaults remain active.

The first POC is discovery and diagnosis only. It does not repair data.

## 3. First-POC functional requirements

- **POC-BR-01 Table scope:** accept one or more selected tables and verify existence and read access.
- **POC-BR-02 User-defined rules:** support varied business logic, not only a fixed menu of predefined checks, subject to an explicit rule contract and available data.
- **POC-BR-03 Rule interpretation:** preserve original wording and derive an inspectable representation of target scope, fields, condition, evaluation grain, NULL behavior, and violation definition.
- **POC-BR-04 Rule executability:** determine whether a rule can be translated into a deterministic check with available metadata, data, and tools. Surface ambiguity rather than guessing.
- **POC-BR-05 Rule precedence:** user rules override conflicting defaults in the same scope; non-conflicting defaults remain active; conflicts between user rules are surfaced. Safety controls are not overridable business rules.
- **POC-BR-06 Built-in defaults:** provide general checks for structural compatibility, malformed values, null patterns where requiredness is known, duplicate candidates, and key/relationship integrity where metadata supports them. Do not invent business constraints.
- **POC-BR-07 Deterministic execution:** execute checks through SQL or equivalent tools; do not inspect large tables row by row with an LLM.
- **POC-BR-08 Evidence-backed findings:** report rule, affected table/fields, violation definition, count/rate, denominator, examples or evidence references, execution scope, and limitations.
- **POC-BR-09 Diagnostic report:** summarize scope, rule coverage, execution status, findings, severity where justified, and unresolved/unsupported rules.
- **POC-BR-10 Read-only boundary:** do not modify source tables.

## 4. Later-stage capabilities

Semantic catalogs, entity resolution, remediation, approvals, rollback, incremental production scheduling, governed data serving, and downstream Agent integration remain broader project goals, not first-POC deliverables.

## 5. Non-functional requirements

Scalable database-native execution; explainable evidence; versioned rules and checks; execution traceability; cost awareness; and portability across data engines.

## 6. Open design decisions

Exact rule input format, table access method, compute engine, scale limits, severity policy, and initial business domain remain open.
