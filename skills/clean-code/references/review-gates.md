# Clean Code review gates

Apply the normative CC rules and exceptions in [the skill](../SKILL.md), and applicable clean-design rules. Diagnostic evidence thresholds explain heuristic findings; they do not waive a directly observed standards violation. New/affected code must comply unless justified; historical debt is scoped separately.

These are concise, original review questions derived from *Clean Code* (2008), not a checklist formally defined by the book or a reproduction of its text.

| Gate | Pass condition | Book basis |
| --- | --- | --- |
| Meaningful names | Names reveal intent and responsibilities, distinguish concepts and do not unnecessarily expose implementation mechanics or mislead about effects. | Chapter 2 |
| Focused functions | Each function expresses one coherent task at a consistent conceptual level; supporting details do not obscure higher-level intent. State changes, external interactions, failure behaviour and ordering are understandable from the contract and context. | Chapter 3 |
| Useful comments and formatting | Comments explain necessary context rather than restating or excusing code; related behaviour and information stay conceptually close, with principal behaviour understandable before supporting details. | Chapters 4–5 |
| Objects and data | Objects protect behavioural abstractions; data structures expose intentional data. Interactions use meaningful responsibilities and established contracts without unnecessary knowledge of another component's internals. Avoid hybrids that leak internals without clear benefit. | Chapter 6 |
| Clear error handling | Failures retain meaning and context; error paths do not obscure the normal flow or silently lose failures. | Chapter 7 |
| Managed boundaries | Existing capabilities and guarantees are understood and used appropriately; third-party details stay at boundaries protecting meaningful responsibilities and consumer needs. Custom mechanisms and abstractions have demonstrable value without duplicating adequate functionality or adding avoidable coupling, complexity or behavioural risk. | Chapter 8 |
| Clean tests | Tests are readable, focused, fast, independent, repeatable, self-validating and written in time to guide the change. | Chapter 9 |
| Cohesive classes and modules | Behaviour belongs with the responsibility, policy or state it serves, not scattered across unrelated components merely for reuse or convenience. Independent change drivers are separated when warranted; interfaces and dependencies support actual consumers without ceremonial indirection. | Chapter 10 |
| Separated construction and use | Composition is distinct from runtime policy; system structure supports the required concerns without needless machinery. | Chapter 11 |
| Simple emergent design | Behaviour has credible tests, duplicated knowledge is removed, and structure and interactions express intent. Extraction clarifies responsibility, improves cohesion, protects a meaningful boundary or reduces change cost; moving code alone is not improvement. Meaningful boundaries are retained and unnecessary elements eliminated. | Chapter 12 |
| Deliberate concurrency | Shared state, synchronisation, ordering and shutdown have explicit ownership and relevant tests when concurrency exists. | Chapter 13 |
| No unexplained smells | Concrete naming, function, duplication, coupling and dead-code concerns have been investigated rather than accepted mechanically. | Chapter 17 |

## Applying the gates

These gates establish engineering quality during implementation, refactoring and independent review.

Apply the relevant gates actively to the requested scope.

A general engineering review or implementation approval must assess structural quality as well as behavioural correctness. A focused review may select only the relevant gates.

Apply the relevant quality gates during first-pass implementation and technical planning.

Use the active EGM skill or assigned review contract for independent reviews.

Passing builds, tests or architectural checks alone does not establish implementation quality.

- Inspect evidence in the requested scope. Use changed code and necessary context for a changeset; use the declared inventory for an explicit broad review. Check whether organisation reflects meaningful responsibilities or an accumulation of loosely related operations.
- Actively investigate misplaced behaviour, mixed abstraction levels, artificial delegation, duplicated knowledge and unnecessary indirection. Do not wait for a runtime defect to justify examining structural quality.
- Report a failed gate with location, observed evidence and applicable rule. A directly observed normative violation without justification is noncompliance; explain its impact without requiring a runtime defect.
- Use [abstraction decisions](../../clean-design/references/abstraction-decisions.md) to assess capability use and boundary value. Enforce CC-10 function and CD-10 class/module limits unless a specific justified exception applies. Do not invent additional limits, including assertion counts.
- Treat a smell label alone as a question; establish the underlying rule and source evidence. Do not demand runtime harm for a confirmed structural violation. Respect language semantics, accepted trade-offs, documented exceptions and deliberate repository choices.
- Do not prescribe or prohibit language constructs, implementation techniques or design patterns; evaluate their suitability within the actual design.
- Use the [review principles catalogue](principles/index.md) for heuristic meanings, applicability, exclusions and evidence thresholds. Open the known family directly; use the index only for lookup.
- In a finding's **Principles** field, cite only the applicable code/concept or exact repository rule. Do not invent codes or attribute modern platform rules to the book.
- During implementation or refactoring, resolve material failures within authority and scope or disclose the blocker.
- During review, recommend a remedy without editing.
- Severity expresses impact, not how many preferences were violated. Use the [review classifications](review-standards.md#severity-and-confidence).

Build execution, compatibility, scope protection and truthful reporting are [operational safeguards](verification.md), not additional gates claimed to come from the book.

Follow [verification guidance](verification.md) for executable evidence.

## Structural assessment

Evaluate the resulting implementation as a coherent design, not merely as a collection of individually correct operations.

### Functions and orchestration

Inspect whether the main execution path communicates its purpose at a consistent level of abstraction.

Investigate functions that combine retrieval, policy decisions, substantial transformations, external effects, resource management and recovery details without a clear organisation.

Determine whether named operations would make the intent clearer while preserving ownership, ordering and correctness.

Private methods are legitimate abstraction boundaries when they express cohesive operations, even when they have only one caller.

Do not require additional types or interfaces when meaningful function-level decomposition is sufficient.

Use [readability guidance](readability.md).

### Responsibilities and ownership

Inspect whether types own coherent responsibilities and whether independently changing policies or effects are appropriately separated.

Investigate duplicated policy, unclear resource ownership, misplaced behaviour and dependencies that expose another component's implementation mechanics.

Distinguish legitimate coordination from accumulated unrelated responsibilities.

Moving behaviour into another class does not resolve an existing responsibility or abstraction problem unless the resulting design improves ownership, cohesion or comprehension.

Use [design principles](../../clean-design/references/design.md) and [abstraction decisions](../../clean-design/references/abstraction-decisions.md).

### Simplicity and conceptual integrity

Inspect whether implementation complexity is justified by established requirements, invariants and credible failure modes.

Determine whether successive fixes have accumulated branches, flags, locks, wrappers, helpers or defensive mechanisms around an unsuitable design.

Prefer a cohesive design that preserves required guarantees with the least necessary complexity.

Apply CD-09 first: check whether the mechanism can be eliminated or replaced by an existing capability that preserves the required guarantees. Compare total concepts, state, dependencies, duplication and navigation. Do not treat additional abstractions, smaller files or reduced line counts as independent evidence of improvement. Do not require arbitrary decomposition where a specific justified exception yields a simpler complete design.

Use [emergent design](../../clean-design/references/emergent-design.md).

## Gate decisions

A gate is satisfied when inspected evidence establishes that the applicable engineering condition is sufficiently met.

Distinguish:

- Satisfied: sufficient supporting evidence.
- Material defect: concrete evidence establishes an unacceptable departure.
- Unverified: relevant evidence or context is missing.
- Not assessed: the concern was not inspected.
- Not applicable: the concern does not apply to the requested scope.

Do not equate absence of a reported finding with a satisfied gate.

Do not require a separate report for every gate or mechanically enumerate every principle during routine implementation.

For general reviews, assess every applicable mandatory rule and limit across the requested target and necessary direct collaborators; do not stop at the first finding. Disclose meaningful assessment coverage and limitations; consolidate findings rather than emitting a compliance checklist.

For implementation-quality approval, confirmed in-scope normative violations in new/affected code require correction or a justified exception independently of behavioural test results.

For focused source-only reviews, missing executable evidence limits runtime conclusions but does not invalidate structural findings.

Use [review standards](review-standards.md) for classification and acceptance decisions.

## Language style and skill conventions

Load only applicable language skills when language-specific semantics or conventions matter. Their rules do not impose an application architecture.

Check whether contracts express their ownership and mutation semantics, and whether meaningful translations preserve their guarantees.

Follow applicable repository and language conventions.

No particular type shape or implementation technique is itself evidence of good design.

## Coverage Risk Gate

This is additional verification guidance, not a book-defined gate. Apply CC-10 and CD-10 for implementation complexity; coverage/CRAP targets require actual repository policy. Do not confuse a risk metric with a mandatory skill limit.

| Evidence / condition | Reviewer action |
| --- | --- |
| Changed code has complex, uncovered behaviour | Investigate concrete risk and request meaningful tests or justified simplification; a score alone is not a defect. |
| Complexity exceeds CC-10/CD-10 without a valid exception | Report noncompliance; compare meaningful alternatives and explain impact. |
| A repository defines numeric coverage or complexity targets | Cite that policy, its scope and measured evidence; account for approved exceptions. |
| Required method complexity, coverage, baseline or test evidence is missing | Mark the affected decision unverified; do not invent a score or pass. No branch points means branch coverage is N/A. |
| Untouched legacy hotspots exist | Record relevant debt separately; do not fail solely for historical scores outside the change. |

Inspect risk-relevant failure paths, state changes and externally visible effects. A low score does not waive meaningful behavioural verification.

Record the relevant hotspot evidence in the active workflow’s report when required.

In review mode, report without editing or unauthorised collection.

Severity follows impact, not a metric alone.

Prefer tests and local simplification, not an architecture rewrite solely because of CRAP.