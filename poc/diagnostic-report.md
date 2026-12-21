# POC Diagnostic Report Contract

## 1. Purpose

The report is the primary business output of the first POC. It must let a business or data owner understand what was checked, what failed, how serious the issue may be, and how to verify the evidence.

## 2. Report sections

The report is a decision-support artifact for data/business owners. Its first screen must communicate the assessment status, the most important confirmed findings, and material limitations before exposing technical execution detail. The report must not imply that the Skill has repaired data or that recommendations have been carried out.

### A. Executive summary
- a plain-language overall assessment: issues found, no violations found in the inspected scope, or assessment incomplete;
- the most decision-relevant findings and material limitations;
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
- classification kept separate from priority/severity and diagnostic confidence;
- a short plain-language explanation of why it matters, limited to known business context;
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

## 3. Classification, priority, and confidence

Keep these concepts separate:
- **Classification:** confirmed violation, anomaly signal, unresolved, or execution limitation.
- **Priority:** an ordering for follow-up based on supplied business criticality and defensible evidence such as affected volume/rate and scope. Do not invent business severity when criticality is unknown.
- **Confidence/evidence strength:** explain which evidence supports the conclusion and what remains uncertain. Do not invent an AI-generated confidence percentage unless a validated calibration method exists.

## 4. Counting and sampling rules

- A violation rate must state its denominator.
- Exact counts must come from a complete defined scan or exact engine result.
- Sampled estimates must be labeled as estimates with sample size and method.
- Representative examples must not be presented as exhaustive evidence.
- Overlapping findings may be grouped, but each original rule-to-finding relationship must remain traceable.

## 5. Report language

Use precise statuses:
- **Violated:** executed check found one or more records/groups violating the rule.
- **Passed:** check completed over the declared scope and found no violations.
- **Unresolved:** rule meaning or required context is insufficient.
- **Not executed:** check could not run due to capability, permission, or policy limits.
- **Partial:** only part of the declared scope was checked.
- **Failed:** execution error prevented a valid result.

Do not turn anomaly signals into confirmed business violations without an applicable rule or validated expectation.


## 6. Visual design and interaction quality

The standalone HTML should look and feel like a polished, premium data product rather than a generic BI dashboard or developer log.

- Use a restrained visual system: neutral page surfaces, high-contrast text, one controlled brand accent, and semantic status colors used consistently.
- Use strong typography hierarchy, generous whitespace, consistent spacing, subtle borders/shadows, and carefully aligned layouts. Avoid loud gradients, excessive decoration, and oversized KPI tiles without context.
- Establish a clear visual reading order: report masthead and scope; overall assessment and coverage; priority findings; finding details; recommended next actions; rule coverage and reproducibility.
- Make priority findings visually scannable through concise titles, affected assets, counts with denominators, and clearly labelled classification/priority. Keep technical details secondary and expandable.
- Design status badges, exact/estimated labels, and incomplete-scan warnings consistently; never rely on color alone.
- Tables must be readable, aligned, and responsive. Use horizontal overflow where necessary rather than shrinking text to illegibility.
- Use charts only when they communicate a meaningful, labelled, decision-relevant pattern. No decorative gauges, arbitrary scores, or charts that duplicate nearby numbers.
- Design explicit empty, partial, unresolved, and failed states with the same care as successful results. Do not let visual polish obscure limitations.
- Use semantic HTML, keyboard-accessible controls, visible focus states, and adequate contrast.
- Keep all CSS/JavaScript inline and avoid external fonts, scripts, images, or CDNs so the report remains self-contained and works offline.
- Do not add decorative imagery or illustrations unless they materially improve comprehension.

The visual quality review must check the complete report—not only the first screen—including finding details, long tables, empty states, and narrow-screen layouts.
