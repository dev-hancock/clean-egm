# Review standards

## Engineering findings

Behaviour, readability, design and architecture are distinct concerns. Passing tests do not establish maintainability. Source can establish a real structural defect without a runtime failure. A preference, pattern name, size limit or unfamiliar technique is not proof of a defect.

## Evidence and materiality

For a finding, give the exact source location, concrete evidence, applicable rule or contract, actual consequence, smallest useful remedy, severity and confidence. Explain blocking impact when assessing acceptance. Inspect relevant callers and contracts; consider accepted trade-offs and counter-evidence. For behavioural findings identify the trigger and promised outcome. For structural findings explain what is hard to understand, where responsibility is wrong or what costs more to change. A meaningful improvement may be optional rather than a defect.

## Finding classification

- **Confirmed defect:** Evidence establishes a real departure from required behaviour, controlling rules or justified structural quality.
- **Uncertain risk:** A plausible concern needs a specific missing fact, test or measurement.
- **Optional improvement:** A useful change that does not correct a material defect.

Do not promote speculation or demote a real structural problem because the code currently works.

## Severity and confidence

- **P1:** Material correctness/reliability problem or serious architecture, design or maintenance problem.
- **P2:** Material readability, design, change-cost, architecture or robustness problem.
- **P3:** Minor issue with a documented violation or concrete consequence; omit preference-only noise.
- **High confidence:** Direct source evidence or reproduced result. **Medium:** Supported reasoning with an important assumption. **Low:** A plausible concern requiring further evidence.

Severity is impact; confidence is strength of evidence. Neither alone decides acceptance. These are engineering report classifications, not book-defined ratings.

## Acceptance and blocking findings

Compare the result to agreed requirements, approved decisions, applicable standards, affected contracts and the stated quality objective. A structural defect can block a structural refactoring even when behaviour is preserved. Missing evidence for a required guarantee blocks unconditional approval but is not automatically a proven defect. Do not block on unrelated historical issues, subjective preferences or optional improvements. Do not invent requirements to eliminate a risk.

## Source-only reviews

Source can establish static or structural facts. State checks not performed and runtime guarantees that remain unverified. Runtime execution is not required to complete an expressly source-only review. Never imply executed equivalence. No edits. Use the caller's report format.

## Review guidance

Use [review gates](review-gates.md) and the [principles index](principles/index.md) only for a concrete concern or lookup; do not audit every heuristic. The active workflow owns review order, permissions, correction and approval. Report evidence, not a catalogue of rules.
