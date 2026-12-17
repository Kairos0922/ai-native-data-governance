# AI-Native Data Governance

Research and design of an AI-native approach to enterprise data lake governance, with the goal of turning accumulated, heterogeneous, low-quality structured data into trustworthy, traceable, and Agent-ready data assets.

> **Current stage:** Methodology research and proof of concept (POC). The first POC will be carried by an AI Data Governance Skill. A standalone governance system will be considered only after the methodology has been validated.

## Why this project exists

Enterprise data lakes accumulate structured data from multiple applications over many years. Data ingestion is not centrally controlled, and upstream systems may use inconsistent schemas, identifiers, field meanings, and business rules. As a result, data may be technically queryable but not reliable enough for Agents to consume.

This project explores how AI can help discover, understand, diagnose, govern, and validate such data at scale.

## Goals

1. Discover data assets and characterize their structure, distributions, lineage, and relationships.
2. Identify and diagnose data quality issues with evidence and impact analysis.
3. Understand field semantics and cross-system entity identity.
4. Propose risk-aware, auditable remediation plans.
5. Execute approved transformations through deterministic data-processing tools.
6. Independently validate whether governance improves data quality and downstream Agent outcomes.

## Scope

The initial focus is **large-scale structured data** (including data lakes with billions of records), with comprehensive quality governance across:

- Structural quality
- Semantic quality
- Entity quality
- Relationship quality
- Factual quality

The project assumes that data ingestion cannot be centrally controlled. Governance therefore starts from accumulated historical data and operates as an independent, incremental process inside or alongside the data lake.

## Guiding principles

- Preserve raw source data; do not destructively overwrite it.
- Keep governance outputs separate from raw data.
- Use AI for interpretation, diagnosis, candidate generation, and decision support.
- Use SQL, Spark, or equivalent deterministic engines for large-scale scans, transformations, and validation.
- Require evidence, confidence, provenance, versioning, and traceability for governance decisions.
- Treat low-confidence or high-impact changes cautiously; require human approval where appropriate.
- Make entity merges, splits, and remediation operations reversible.
- Measure success through independently verified data quality and real Agent-consumption tasks, not formatting success alone.

## First POC: Skill-driven methodology validation

The first POC will use an AI Data Governance Skill as the methodology carrier, rather than building a full platform.

The POC should validate an end-to-end loop:

**Discover → Diagnose → Plan → Approve → Execute → Evaluate → Publish → Learn**

It should use a bounded but realistic business data domain and a representative dataset. The goal is to validate whether the methodology works, what evidence and tools it requires, where automation is safe, and where human review is necessary.

The Skill is not the governance system itself. It should encode workflow guidance, methodology, standards, and tool-use instructions. Large-scale data processing remains the responsibility of external data tools and compute engines.

## Repository structure

- `requirements/`: business context, problem definition, requirements, and objectives.
- `poc/`: POC scope, experiment design, Skill design, and acceptance criteria.
- `research/`: quality model, semantic understanding, and entity resolution.
- `architecture/`: conceptual target architecture and governance capabilities.
- `design/`: governance data model, lifecycle, remediation, and evaluation.
- `roadmap/`: staged evolution from POC to a scalable system.

## Status and decision discipline

Documents distinguish between:
- **Confirmed context / decisions:** explicitly established in project discussions.
- **Proposals:** recommended approaches that have not yet been validated.
- **Open questions:** information still needed to make a sound design decision.
- **POC findings:** evidence collected from experiments; none should be claimed before testing.

The repository is a living research record. It should preserve decisions and evidence, not merely transcripts of conversations.
