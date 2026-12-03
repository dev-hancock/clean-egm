# Review standards

Apply the normative CC rules in [Clean Code](../SKILL.md) and CD rules in the installed clean-design skill, alongside applicable architecture, language and repository standards. Behavioural correctness and implementation quality are independent. A directly observed violation of a controlling rule, including an exceeded mandatory complexity limit without a valid exception, establishes noncompliance; no runtime failure or historical incident is required.

## Evidence and scope

Cite exact source, applicable rule, observed evidence (including a count or defensible lower bound for a limit), consequence, proposed remedy, severity and confidence. For behavioural findings establish trigger and promised outcome. For structural findings describe the unnecessary cognitive burden, duplicated knowledge, invalid state or ownership problem. The rule and source evidence establish a violation; consequence determines impact. A smell name alone is not sufficient. Inspect relevant contracts and counter-evidence; compare realistic alternatives for material structural concerns, including illustrative code where useful. Preserve ordering, effects, failure and lifecycle guarantees. Never claim a proposed change is verified unless checked.

For a general implementation-quality review, assess all applicable mandatory CC/CD and language rules and limits for the target; inspect directly associated types when needed to assess ownership or invariants. Do not stop at the first finding. Consolidate related violations and report material coverage limitations, not a verbose compliance checklist. Focused reviews remain scoped to the requested concerns.

For material complexity, apply CD-09: compare eliminating or replacing unnecessary mechanisms before proposing decomposition. Check the complete candidate design for displaced complexity and newly introduced violations. A smaller method or file does not establish a better design. Distinguish verified alternatives from candidates with unresolved contract constraints.

Distinguish new/changed code, pre-existing debt and unknown provenance. An explicit source review assesses the target regardless of history. Scope controls correction authority, not the existence of a violation.

## Classifications

- **Confirmed defect / standards violation:** A concrete departure from required behaviour or an applicable engineering standard without a valid exception. Do not downgrade it to optional because it works.
- **Uncertain risk:** A specific missing fact prevents determining whether a violation or behavioural defect exists.
- **Justified exception:** The rule, constraint and concrete reason for deviation are established. Not a defect; state the exception if material.
- **Optional improvement:** A reasonable alternative to already compliant code; not a remedy for an unresolved violation.
- **Historical debt:** A confirmed violation outside the authorised correction scope; identify separately where relevant.

## Severity and confidence

- **P1:** Serious correctness, reliability, architectural or maintenance problem.
- **P2:** Material implementation/design noncompliance or material correctness, change-cost, comprehension or robustness concern.
- **P3:** Minor confirmed noncompliance or low-impact defect; still a correction requirement for new/affected code unless justified.
- **High confidence:** Direct source evidence or reproduced result. **Medium:** Supported reasoning with an important assumption. **Low:** A plausible concern needing evidence.

Severity expresses impact, not whether a rule is mandatory. Confidence expresses evidence strength. Group related violations rather than multiplying findings.

## Acceptance

For implementation-quality approval, unresolved confirmed in-scope violations in new or affected code require correction or an established exception, regardless of severity or green tests. Do not require a second proof of runtime harm. Unverified required guarantees prevent unconditional approval but are not proven defects. Do not block a narrow authorised repair solely for unrelated historical debt; disclose relevant retained violations and reasons. A behavioural-only acceptance assessment must not be represented as engineering-quality approval. Do not invent requirements or impose scope expansion.

## Source-only review

Report static findings and state execution limitations. Do not edit source or run unauthorised checks. Use the caller's output format. Load [review gates](review-gates.md) for applicable assessment dimensions and the [principles index](principles/index.md) for specific heuristic explanations. The workflow owns scheduling and approval, not engineering standards.
