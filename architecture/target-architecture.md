# Conceptual Target Architecture

## 1. Architectural intent

The target architecture separates data understanding and governance decisions from large-scale deterministic data processing. It is a conceptual destination, not a requirement to build all components during the POC.

## 2. Logical layers

1. **Enterprise Data Lake** — raw and existing structured datasets across source applications.
2. **Governance Foundation** — asset metadata, schema catalog, semantic definitions, lineage, quality rules, entity registry, and governance knowledge.
3. **AI Governance Intelligence** — discovery interpretation, semantic understanding, issue diagnosis, entity candidate assessment, and remediation planning.
4. **Governance Execution** — SQL/Spark or equivalent jobs for profiling, transformation, mapping, deduplication, and validation.
5. **Governed Data Layer** — standardized outputs, mappings, unified entity views, trusted relationships, provenance, and quality status.
6. **Agent Data Consumption** — governed query interfaces, semantic access, APIs, or other serving mechanisms.

## 3. AI and deterministic execution boundary

AI is suited to:
- interpreting ambiguous metadata and field meaning;
- generating hypotheses and candidate mappings;
- explaining quality findings;
- proposing remediation strategies;
- prioritizing investigation and review.

Deterministic engines are suited to:
- scanning large datasets;
- computing statistics and candidate sets;
- applying explicit transformations;
- executing joins and mappings;
- running repeatable quality checks.

AI should not be asked to inspect billions of rows individually. Expensive reasoning should be targeted to ambiguous cases after scalable filtering.

## 4. Scale-aware analysis

Use a staged approach:

1. **Metadata scan:** inspect catalogs, schemas, partitions, keys, lineage, source, and update metadata without reading every row.
2. **Statistical profiling:** use distributed aggregates, partition-level statistics, sampling, and approximate sketches to identify anomalies.
3. **Targeted deep analysis:** investigate selected fields, partitions, and candidate entity pairs only where evidence indicates a problem.

## 5. Governance intelligence roles

A future orchestrated workflow may use specialized responsibilities:
- Discovery: inventory, profiling interpretation, issue candidates.
- Understanding: semantic mapping and business constraints.
- Entity resolution: candidate matching and conflict analysis.
- Remediation: plan generation, risk analysis, and execution specification.
- Evaluation: independent quality and outcome validation.

These are logical responsibilities, not a commitment to deploy five separate agents. The POC may use one Skill-guided Agent with clearly separated stages.

## 6. Raw and governed data separation

- Raw data remains immutable from the governance workflow's perspective.
- Governance decisions and mappings are stored separately.
- Curated outputs are versioned and reproducible.
- Every output can be traced to source versions, rules, approvals, and execution runs.
- Reprocessing and rollback/compensation are designed into consequential operations.

## 7. Open architecture decisions

Storage format, catalog, compute engine, orchestration, metadata services, and Agent serving interfaces are not yet known. Avoid selecting a specific stack until the POC environment and constraints are confirmed.
