# AI-Native Data Governance

Research and design of an AI-native approach to enterprise data lake governance, turning accumulated, heterogeneous, low-quality structured data into trustworthy, traceable, Agent-ready data assets.

> **Current stage:** Methodology research and POC. The first POC is a rule-driven data quality discovery and diagnosis Skill. A standalone governance system will be considered only after the methodology has been validated.

## Why this project exists

Enterprise data lakes accumulate structured data from multiple applications over many years. Ingestion is not centrally controlled, and upstream systems may use inconsistent schemas, identifiers, field meanings, and business rules. Data may be queryable but not reliable enough for Agents to consume.

## Overall goals

1. Discover data assets and characterize their structure, distributions, lineage, and relationships.
2. Identify and diagnose data quality issues with evidence and impact analysis.
3. Understand field semantics and cross-system entity identity.
4. Propose risk-aware, auditable remediation plans.
5. Execute approved transformations through deterministic data-processing tools.
6. Independently validate whether governance improves data quality and downstream Agent outcomes.

## Guiding principles

- Preserve raw source data; keep governance outputs separate.
- Use AI for interpretation, diagnosis, candidate generation, and decision support.
- Use SQL, Spark, or equivalent deterministic engines for large-scale scans and checks.
- Require evidence, provenance, versioning, and traceability.
- Treat low-confidence or high-impact changes cautiously.
- Measure success through independently verified quality, not formatting success alone.

## First POC: Rule-driven discovery and diagnosis

The first POC deliberately narrows the business objective to **finding and diagnosing data problems**, not repairing them.

The user provides (1) the tables to inspect and (2) business rules defining valid data. The Skill interprets the rules, combines them with applicable built-in general-purpose checks, executes checks through deterministic data tools, and produces an evidence-backed diagnostic report.

**Rule precedence:** user-provided business rules have the highest priority and override conflicting built-in defaults within the same scope. Non-conflicting defaults remain active. Conflicts between user rules must be surfaced. Operational safety controls—such as read-only source access and execution limits—are not business rules and cannot be overridden by them.

The POC must test whether varied business requirements can be translated into unambiguous, executable checks and whether findings are accurate, explainable, and useful.

## Repository structure

- requirements/: business context, problem definition, and requirements.
- poc/: POC scope, experiment design, rule model, diagnostic report, and acceptance criteria.
- research/: quality model, semantic understanding, and entity resolution.
- architecture/: conceptual target architecture.
- design/: governance lifecycle and evaluation.
- roadmap/: evolution from POC to a scalable system.

## Status discipline

Documents distinguish confirmed decisions, proposals, open questions, and measured POC findings. The repository is a living research record, not a transcript archive.
