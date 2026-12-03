---
name: clean-code
description: 'Write, implement, modify, refactor and review clean source code. Enforce function size, argument and variable limits, single-level abstraction, naming, readability, control flow, duplication, comments, error handling, concurrency, tests and verification. Apply before coding and when assessing implementation quality in any language.'
argument-hint: 'write, change, refactor or review code'
---

# Clean Code

Produce code a maintainer can understand, change and verify. Correctness, readability and maintainability are independent requirements. Working code that violates the standards below is not a completed implementation.

## Scope and authority

- Apply these standards to all new code, including additions to an existing system. Apply them to affected existing operations when modifying or refactoring them, preserving their contracts. Do not rewrite unrelated legacy code.
- In a narrow production repair, preserve safety, compatibility and scope; defer pre-existing violations only with a concrete reason. Do not introduce new violations or make existing ones worse without justification.
- In a review, assess the requested source even if its history is unknown. Report actual violations; distinguish new/changed, pre-existing and unknown provenance. Do not assume that reviewing code authorises editing it.
- Honour explicit user/repository policy, fixed external contracts and language constraints. Identify actual conflicts, not convenient local precedent. An explicit stricter repository rule applies; an explicitly authorised exception can supersede a default limit. Do not silently waive a rule.
- The CC rules below are normative skill standards inspired by Clean Code, not a transcription or numerical limits attributed to Robert C. Martin. Supporting references explain techniques and must not weaken these standards. Apply clean-design for responsibility and representation decisions and the applicable language skill. Discover companion skills by name when installed separately.

## Mandatory implementation standards

| Rule | Requirement |
| --- | --- |
| CC-01 | Give each function one coherent operation. Separate distinct phases, decisions and effects into intention-revealing operations. |
| CC-02 | Keep one level of abstraction per function. Use the Stepdown Rule: express WHAT happens before HOW; do not interleave orchestration with mechanical parsing, construction, mutation or recovery details. Keep safety-critical order and ownership visible. |
| CC-03 | Use descriptive, precise, consistent names for concepts, units, decisions and effects. Avoid unexplained literals, abbreviations and misleading names. |
| CC-04 | Minimise active state, parameters, branches and nesting. Name non-obvious predicates and meaningful transformations. Use guard clauses when clearer; do not hide control flow in clever expressions. |
| CC-05 | Do not use flags to select distinct operations. A boolean that represents an actual fact or simple filter is legitimate; name it and preserve its semantics. |
| CC-06 | Maintain one authoritative expression of each rule. Eliminate repeated knowledge, not merely similar syntax. |
| CC-07 | Make mutation, I/O, errors, ordering, cancellation, concurrency and resource ownership explicit. Never suppress a failure or a diagnostic to appear successful. |
| CC-08 | Document non-obvious intent, constraints, units, protocols and invariants. Use accurate concise module/API summaries when they aid discovery; do not restate the code or excuse unclear code with comments. |
| CC-09 | Keep tests focused, expressive and capable of detecting incorrect behaviour. Verify required success and failure paths using appropriate evidence; never claim unperformed checks passed. |
| CC-10 | Meet the complexity limits below or establish a specific exception. |

## CC-10 — complexity limits

Plan within the target. Treat a maximum as a hard default: exceeding it is a standards violation unless a concrete exception applies.

| Measure | Target | Maximum without justification |
| --- | ---: | ---: |
| Executable statements per function | 5 or fewer | 10 |
| Explicit parameters per function | 0–2 | 3 |
| Variables simultaneously in scope, including parameters | 5 or fewer | 5 |
| Control-flow nesting | 1 | 2 |
| Cyclomatic complexity per function | 1–3 | 5 |

Apply to functions, methods, constructors, local functions, nontrivial accessors and lambdas, including handwritten tests. For class/module size use clean-design CD-10; do not duplicate its limit here.

Counting: count declarations with initialisation, assignments, calls, returns, throws and control-flow statements (including their nested bodies); exclude comments, braces and formatting. Count a conditional expression or switch expression as one enclosing statement but account for its decisions in complexity. Count all explicit parameters, including optional, cancellation and dependency parameters. Count simultaneously in-scope parameters and local bindings, including loop, pattern, out and deconstruction variables; exclude fields and implicit receivers. Count nested control-flow bodies, not the function's outer body. Estimate cyclomatic complexity as 1 plus decision points (branches, loops, non-default switch arms, catches, conditional expressions and short-circuit boolean decisions). If repository tooling defines the metric, use its definition and state the basis. Do not invent exact counts when uncertain.

Do not game limits with dense expressions, oversized lambdas, ambient state, hidden dependencies, parameter bags or arbitrary helper chains. Use meaningful named operations and cohesive inputs. Evaluate the complete call path.

## Exceptions

Identify the rule, exact location, actual constraint and why a compliant alternative is worse or cannot preserve an authorised guarantee. A fixed callback/override signature, provider-translated expression, necessary atomic or resource lifetime boundary, exhaustive data table, generated code or evidenced performance requirement may justify a narrow exception. A genuine simple construction with a fixed contract may justify a longer signature. Preserve the constraint; minimise the deviation.

Passing tests, no known bug, one high-level class purpose, one current caller, private access, fear of adding a named method, or speculative performance concerns are not justifications. Do not create an exception simply because the code already exists. Report material exceptions concisely in the normal result; no separate document or approval loop is required. Do not add a source comment solely to satisfy reporting.

## Apply before writing code

1. Analyse the required behaviour, contracts, effects and failure paths. Identify meaningful operations and inputs before writing the implementation. Apply clean-design for concept ownership and invariants.
2. Implement within CC-01–CC-10 from the first pass. Express the main flow at one level of abstraction; put mechanical detail behind named cohesive operations. Apply clean-design CD-09 before writing custom machinery or decomposing an existing mechanism. Use sufficient existing capabilities directly. Keep simple code direct.
3. Validate the changed source against the standards, including function limits and exceptions. Correct unjustified violations within scope before handoff. Run relevant permitted checks after the final change; disclose blockers and unverified guarantees. Do not create a separate iterative refinement workflow.

## Apply when reviewing

- In a general review, assess every applicable CC rule and complexity limit across the target and relevant direct collaborators; do not stop after the first material finding. For a focused review assess the requested concerns and relevant governing rules. Inspect the actual implementation and relevant context, not only its tests. Assess engineering quality independently of behavioural correctness. A directly observed rule violation with no applicable exception establishes implementation-quality noncompliance; no runtime failure or historical maintenance incident is required.
- For material structural concerns compare a realistic behaviour-preserving alternative, with illustrative code when necessary to demonstrate its advantage. First challenge unnecessary mechanisms under clean-design CD-09; compare whole-design complexity as well as local compliance. Do not reject a straw-man alternative and then assume the original is optimal.
- Classify findings using [review standards](references/review-standards.md). Separate required corrections, justified exceptions, uncertain risks, optional improvements and historical debt. Do not demote a standards violation merely because it works. Respect the requested review scope; a focused review need not audit unrelated rules.

## Examples

Avoid a function that validates a request, calculates a result using several loops and writes the result directly. Express the operation as `Validate(request); result = Calculate(request); Save(result);` with meaningful names, clear failure semantics and cohesive ownership. Do not replace it with a chain of forwarding methods that merely hide the same complexity. See [reading flow](examples/reading-flow.md) and [standards examples](examples/standards.md).

## Load relevant supporting knowledge

| Concern | Reference |
| --- | --- |
| Naming, functions, abstraction levels, comments | [Readability](references/readability.md) |
| Failure, cancellation and recovery | [Reliability](references/reliability.md), [Concurrency](references/concurrency.md) |
| Tests and behavioural proof | [Testing](references/testing.md), [Behavioural assessment](references/behavioural-assessment.md) |
| Execution and acceptance evidence | [Verification](references/verification.md), [Evidence and acceptance](references/evidence-and-acceptance.md) |
| Findings and compliance | [Review standards](references/review-standards.md), [Review gates](references/review-gates.md) |
| Worked comparisons | [Standards examples](examples/standards.md), [Successive refinement](examples/successive-refinement.md) |
| Specific heuristic or smell | [Principles index](references/principles/index.md), [Diagnostics](references/refactoring-smells.md) |

Load only relevant references; these core rules always apply. This skill defines implementation quality, not an EGM workflow, permission, delivery stage or release decision.
