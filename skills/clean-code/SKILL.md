---
name: clean-code
description: 'Implementation quality and correctness guidance for readable, expressive, dependable code. Use for naming, functions, comments, errors, concurrency, reliability, tests, verification and evidence-based code review standards.'
argument-hint: 'implementation quality, testing or verification'
---

# Clean Code

Write code that another developer can understand, change and verify without guessing what it does.

# Core Mandates

1. **Correctness First:** Follow the agreed behaviour and repository rules. Do not change a contract to make the code easier to write.
2. **Make Intent Obvious:** Give names to meaningful decisions and operations. Make important effects and failures visible.
3. **Keep It Simple:** Keep straightforward code inline. Do not add a layer, interface or service merely to make code shorter.
4. **Prove the Behaviour:** Check the promised outcomes, including failure. Never claim that an unperformed check passed.

# Instructions

1. Read the affected code and the contracts it must satisfy. Identify what must change and what must stay the same.
2. Read the complete operation. Can a reader explain what it does without decoding every expression? If not, compare a clearer version that names meaningful decisions, transformations and recovery steps.
3. Check that the proposed code preserves results, errors, evaluation order, state changes, cancellation, resource lifetime and synchronization where applicable.
4. Use the repository's established conventions and existing capabilities. Do not invent another framework or force a pattern merely to satisfy a principle.
5. Stop when the assigned change is clear, correct and supported by relevant evidence. Do not turn a local task into a full codebase audit.

# Reference Material

Read only the reference that answers your current question. Open examples when a comparison is useful; do not copy their decomposition mechanically.

| If you need to... | Read |
| --- | --- |
| Make code easier to follow | [Readability](references/readability.md) |
| Handle failure or recovery | [Reliability](references/reliability.md) |
| Reason about shared state or concurrent work | [Concurrency](references/concurrency.md) |
| Design meaningful tests | [Testing](references/testing.md) |
| Judge whether a test actually proves the required behaviour | [Behavioural assessment](references/behavioural-assessment.md) and [test adequacy example](examples/test-adequacy.md) |
| Decide whether required behaviour is established | [Evidence and acceptance](references/evidence-and-acceptance.md) and [acceptance evidence example](examples/acceptance-evidence.md) |
| Establish evidence before making a claim | [Verification](references/verification.md) |
| Judge the impact of a code finding | [Review standards](references/review-standards.md) |
| Compare complete versions of a difficult operation | [Successive refinement](examples/successive-refinement.md) |
| Investigate a specific heuristic or smell | [Principles index](references/principles/index.md) or [diagnostics](references/refactoring-smells.md) |

For responsibility and abstraction decisions, consult Clean Design when relevant. This skill supplies knowledge, not workflow stages, permission or approval. Any additional specialist guidance is selected by the caller or active workflow.
