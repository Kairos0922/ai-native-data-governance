# POC Rule Model and Precedence

## 1. Design objective

Support varied user-defined business rules without reducing the Skill to a fixed list of templates. At the same time, every rule must have precise, inspectable execution semantics. “Arbitrary” means extensible business logic within the capabilities and permissions of the available data engine—not unrestricted code execution or guaranteed interpretation of any natural-language statement.

## 2. Rule lifecycle

1. **Capture:** retain the exact user-provided rule and its source.
2. **Interpret:** identify intent, target assets, fields, scope, and business meaning.
3. **Normalize:** produce a structured representation.
4. **Validate:** check references, types, ambiguity, NULL semantics, feasibility, and conflicts.
5. **Compile:** generate a deterministic query or job.
6. **Review plan:** expose the normalized rule and check logic; require clarification or confirmation when interpretation is materially ambiguous.
7. **Execute:** run within read-only and resource boundaries.
8. **Explain:** report violations, counts, examples, evidence, and limitations.

## 3. Minimum normalized rule contract

Each executable rule should capture:

- rule_id and rule_version;
- origin: user-defined or built-in;
- original_text;
- target_tables and target_fields;
- scope/filter condition;
- evaluation_grain: row, group, table, cross-table, temporal, or entity;
- predicate or expected relationship;
- violation_condition;
- NULL and missing-value semantics;
- required context and assumptions;
- severity or business impact, if supplied;
- execution method and validation method;
- status: executable, needs_clarification, unsupported, or conflict.

This is a conceptual contract; the concrete serialization format remains an implementation decision.

## 4. Rule expressiveness

The POC should test several classes rather than only simple column checks:

- row predicates: a value must satisfy a condition;
- conditional requiredness: a field is required when another condition holds;
- cross-column constraints: values in two or more columns must agree;
- aggregate constraints: uniqueness, count, ratio, or threshold conditions;
- cross-table constraints: references must exist or satisfy a relationship;
- temporal constraints: ordering, validity intervals, or freshness;
- business-specific constraints: rules whose meaning comes from the user's domain knowledge.

Natural-language input may be convenient, but it is not itself an execution specification. The Skill must normalize it, expose the interpretation, and verify that the required data is available.

## 5. Precedence model

Precedence is evaluated by semantic intent and overlapping scope, not merely by rule names.

1. User rules are authoritative for business semantics.
2. If a user rule conflicts with a built-in default over the same scope and intent, the user rule takes precedence.
3. Non-conflicting built-in defaults continue to run.
4. A user rule can explicitly disable a default check within a clearly stated scope.
5. Two contradictory user rules are a conflict requiring clarification; the Skill must not silently pick one.
6. A more specific user rule may override a broader user rule only when the scope and intended exception are explicit.
7. Safety, authorization, read-only boundaries, and resource controls are not business rules and cannot be overridden by rule precedence.

A user rule should not disable unrelated default checks simply because it mentions the same table or field. The conflict must be real and scoped.

## 6. Defaults must be conservative

Built-in defaults are generic quality heuristics, not invented business policy. For example:
- detect malformed values and incompatible types;
- profile null rates, but call NULL a violation only when requiredness is known;
- identify duplicate candidates, but do not assert duplicate entities without sufficient keys/evidence;
- test referential integrity only when the relationship is known or explicitly supplied;
- flag unusual distributions as anomalies for review, not automatically as business-rule violations.

## 7. Handling uncertainty

If a rule is ambiguous, unsupported by available columns, impossible to execute, or too costly under current limits:
- retain the original rule;
- state the precise missing information or limitation;
- do not silently rewrite the business intent;
- do not claim the rule passed;
- include it in the report as unresolved or not executed, with a reason.

## 8. Open decisions

The POC still needs to choose supported user input forms (natural language, structured rule fields, SQL expression, or a combination), the review/confirmation threshold, and the allowed expression capabilities of the execution engine.
