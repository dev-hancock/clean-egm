# Readability: naming, functions, comments, formatting

Apply the normative CC rules and exceptions in [the skill](../SKILL.md), and applicable clean-design rules. Diagnostic evidence thresholds explain heuristic findings; they do not waive a directly observed standards violation. New/affected code must comply unless justified; historical debt is scoped separately.

## Names that communicate rather than decorate

- Name the actual thing or action, using terms the project already uses. Distinguish `messageId`, `claimId` and `correlationId` when `id` would be unclear.
- Name what the caller can observe: `Get` should not save or publish data; `Calculate` should not perform I/O. Name a failure-returning operation so the caller understands what failure means.
- Avoid vague names (`data`, `thing`, `manager`, `utils`), misleading synonyms and unexplained numbers. Avoid names that unnecessarily repeat their surrounding context or encode a collection's current type.
- Prefer positive, accurate conditions such as `CanRetry`. Do not hide a costly query behind a cheap-looking property. Follow the project's language conventions.

## Functions: one meaningful level of intention

- Give the method one coherent job. Make the important decisions and effects easy to see. Keep parsing, SQL and response construction out of the main path when their details obscure the job.
- Prefer clear return values, cohesive parameters and early exits where they simplify the logic. A parameter object must represent a real concept, not hide an awkward signature.
- Make significant mutations and I/O explicit. Use named choices for distinct operations; do not ban an obvious flag such as `includeArchived`. Handle all required cases and give meaningful units and limits names when confusion could cause a bug.

## Expression complexity and abstraction levels

A simple property projection belongs inline. A nested projection that filters, branches, builds objects and converts representations requires a named function when it violates CC-01, CC-02 or CC-10. A query handler should make retrieval and transformation visible. A private function is enough unless the transformation has a larger, separate responsibility. See Clean Design's abstraction decisions for that case.

## Abstraction and reading flow

1. Read the whole enclosing operation. Can a maintainer follow what it does without interpreting every mechanical detail?
2. Compare a complete alternative. Name non-trivial decisions, construction, effects and recovery if doing so clarifies the main path. Do not stop after extracting one block when other material problems remain.
3. A private helper with one caller can be valuable. Opening a helper to see HOW something works is different from having to open it to understand WHAT happens. Do not keep everything inline just to avoid another method.
4. Keep important policy, evaluation order, short-circuiting, side effects, locks, exceptions, cancellation, atomicity and resource ownership/lifetimes visible where the caller needs them. Reject alternatives that change these guarantees without approval.
5. Retain straightforward code. Apply CC-10 limits from the skill. Do not introduce empty forwarding methods, arbitrary extra limits or extra layers for a local extraction. Judge the whole resulting method and helpers, including the failure path.

A structural defect can be real without a failed runtime test. An observed CC/CD rule violation without an applicable exception establishes noncompliance. Explain its maintenance or comprehension impact; do not invent defects from style preferences.

## Worked examples

Use [successive refinement](../examples/successive-refinement.md) for non-trivial comparisons. For specific questions see [reading flow](../examples/reading-flow.md), [intention-revealing expressions](../examples/intention-revealing-expressions.md) and [error handling](../examples/error-handling.md). Clean Design's meaningful-abstraction example compares extraction and retention. Examples calibrate judgement; do not copy their decomposition mechanically.

## Duplication

Remove repeated knowledge that must change together. Similar text may implement different policies; do not couple them merely to remove lines. Look for conflicting defaults, repeated decisions and parallel data that must stay in sync.

## Comments

Explain the reason, constraint, protocol, unit or surprising behaviour the code cannot communicate by itself. Improve unclear code rather than describing it in a comment. Remove stale and commented-out code. Document public guarantees, ordering and intentional optional values where needed. Give important TODOs context and ownership; do not call unfinished behaviour complete.

## Formatting and source organization

Follow configured formatting and established file structure. Keep related code near its use when practical. Meet clean-design CD-10 by separating meaningful responsibilities, not by mechanically splitting files. Do not reformat unrelated code in a focused change.

## Review prompts

What does this operation do? What can change state? What happens on failure? Which extra files must a maintainer open just to understand it? Does the proposed change make those answers clearer?
