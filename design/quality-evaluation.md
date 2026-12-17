# Quality Evaluation and POC Acceptance

## 1. Evaluation principle

A governance proposal is not evidence of a successful governance outcome. Measure the source data before and after remediation, and use validation that is independent of the proposing or executing component.

## 2. Data quality measures

Select measures relevant to the POC domain:

- **Structural:** type conformance, schema compatibility, parse success.
- **Completeness:** required-field coverage and null rates.
- **Validity:** conformance to domain constraints and accepted formats.
- **Uniqueness:** duplicate rate under a defined business key.
- **Relationship integrity:** valid references and expected cardinality.
- **Semantic consistency:** agreement with approved definitions, units, and code sets.
- **Entity resolution:** precision, recall, false-merge rate, false-split rate, and abstention coverage.
- **Factual consistency:** conflicts, freshness, and source-authority compliance.

A metric must have a defined denominator, scope, and computation method.

## 3. Process and governance measures

- finding precision on reviewed samples;
- proportion of findings with adequate evidence;
- diagnosis agreement with human reviewers;
- remediation proposal acceptance rate;
- automated versus reviewed actions;
- execution success and regression rate;
- review effort and cost per validated issue;
- time and compute cost by workflow stage.

## 4. Agent-consumption measures

For representative downstream tasks, evaluate:
- correct entity identification;
- correct retrieval and citation of source facts;
- query success and ambiguity handling;
- task-result correctness;
- ability to expose unresolved conflicts rather than silently selecting a value.

Compare raw-data and governed-data outcomes under the same task set where possible.

## 5. Reference data and independent checks

Use a human-reviewed Gold Dataset or adjudicated sample for entity and semantic evaluation. Include hard negatives and ambiguous cases. Use deterministic validators for transformations and constraints. The Agent that proposes remediation must not be the sole judge of its own result.

## 6. Acceptance approach

Do not set arbitrary universal thresholds before the data and business risk are understood. First establish a baseline, label a representative sample, and agree thresholds with the relevant data/business owner.

The POC should be considered successful only when:
1. it discovers meaningful issues;
2. diagnoses are evidence-backed and appropriately calibrated;
3. risky ambiguity is escalated rather than hidden;
4. execution is reproducible and preserves raw data;
5. independent checks show improvement without unacceptable regression; and
6. downstream use benefits or the experiment clearly identifies the limiting factor.

## 7. Reporting

Report results by quality dimension and issue type. Include false positives, false negatives, unresolved cases, regressions, and limitations. Do not collapse the result into one score that hides trade-offs.
