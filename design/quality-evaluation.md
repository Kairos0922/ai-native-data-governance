# Quality Evaluation and First-POC Acceptance

## 1. Evaluation principle

For the first POC, success means correctly interpreting user-defined rules, executing appropriate checks, and reporting genuine violations with reproducible evidence. A query that runs successfully is not necessarily a correct evaluation.

## 2. First-POC evaluation dimensions

### Rule interpretation
- Does the normalized rule preserve the user's intended business meaning?
- Are target tables, fields, scope, evaluation grain, NULL behavior, and violation conditions correct?
- Are ambiguity and missing context identified rather than silently filled in?

### Rule precedence
- Are conflicting defaults overridden by user rules in the same scope?
- Do non-conflicting defaults continue to run?
- Are conflicts between user rules surfaced?
- Are safety controls kept separate from business-rule overrides?

### Finding quality
- **Precision:** among reported violations, how many are genuine?
- **Recall:** among known violations, how many are found?
- **Count accuracy:** do counts match independent reference calculations?
- **Evidence completeness:** can reviewers reproduce each finding?
- **Deduplication quality:** are overlapping findings consolidated without losing rule traceability?

### Execution quality
- Are full scans, partition-limited scans, samples, partial runs, and failures distinguished?
- Are scan scope, duration, and resource costs recorded?
- Are source tables left unchanged?

## 3. Reference data and independent checks

Build test fixtures containing known valid records, known violations, boundary values, NULLs, malformed values, and contradictory or ambiguous cases. Expected outcomes should be produced or reviewed independently of the Skill.

For aggregate and cross-table rules, create independent reference queries or manually verified expected results. The Agent must not be the sole judge of its own interpretation or output.

## 4. Acceptance approach

Set numeric thresholds only after constructing representative test cases and understanding the business cost of false positives and false negatives.

The POC should demonstrate that:
1. user rules are interpreted faithfully;
2. defaults add useful coverage without contradicting user intent;
3. checks execute reproducibly and safely;
4. findings have defensible precision, recall, and count accuracy;
5. evidence is sufficient for a reviewer to verify the report;
6. ambiguity, unsupported rules, and incomplete scans are clearly disclosed.

## 5. Later-stage measures

After remediation capabilities exist, evaluate before/after quality improvement, remediation regression, entity-resolution accuracy, reviewer effort, and downstream Agent task correctness. These are not first-POC acceptance requirements.
