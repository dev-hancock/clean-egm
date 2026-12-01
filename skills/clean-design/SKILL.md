---
name: clean-design
description: 'Implementation-level software design: responsibility allocation, SOLID, cohesion, coupling, abstraction, composition, object and data modelling, code smell prevention and diagnosis, technical debt and behaviour-preserving refactoring techniques. Use for structural decisions before and during coding or when improving existing design.'
argument-hint: 'design, smell, abstraction or refactoring decision'
---

# Clean Design

Choose the simplest complete design that makes the required behaviour easy to understand and change.

# Core Mandates

1. **Give Every Rule an Owner:** Find where each rule, piece of state and external effect belongs. Keep related responsibilities together.
2. **Reuse Before Inventing:** Check existing code and capabilities before adding another mechanism.
3. **Make Complexity Earn Its Place:** Add an interface, type or layer only if it solves a real problem. Do not create one simply because another type exists.
4. **Preserve the Contract:** A structural change must not silently change results, errors, ordering, state or external effects. Follow the approved architecture.

# Instructions

1. Identify what the proposed code must do and who uses it. If unrelated rules change for different reasons, consider giving them different owners.
2. Compare the simplest complete solution with any proposed extra structure. What does that structure protect, simplify or make easier to change? What new work does it impose?
3. Distinguish a local helper from a new architectural boundary. A helper can clarify a single caller. A new service or interface needs a real responsibility, dependency or supported variation.
4. When a smell suggests a problem, inspect the actual callers, effects and change cost. Do not treat a smell or principle name as proof of a defect.
5. Compare the whole operation, including the failure path. Prefer the clearest alternative that preserves the agreed behaviour. Keep simple operations direct.
6. Resolve material design issues within the authorised change. Stop when more structure adds only navigation or cost. Do not rewrite unrelated code.

# Reference Material

Read the reference that helps settle the current design decision. Do not load the entire catalogue.

| If you need to... | Read |
| --- | --- |
| Decide what belongs together | [Class design](references/design.md) |
| Decide whether to extract a helper, interface or service | [Abstraction decisions](references/abstraction-decisions.md) |
| Compare concrete alternatives | [Meaningful abstraction](examples/meaningful-abstraction.md), [unnecessary abstraction](examples/unnecessary-abstraction.md), or [design decisions](examples/design-decisions.md) |
| Apply a structural change safely | [Refactoring decisions](references/refactoring-decisions.md) and [verification](references/verification.md) |
| Improve a design as you work | [Successive refinement](references/emergent-design.md) |
| Understand a specific design principle | [SOLID](references/solid.md) or [preventative design](references/preventative-design.md) |
| Diagnose a specific smell | The matching file under `references/smells/` or [additional diagnostics](references/additional-diagnostics.md) |
| Apply a particular refactoring | The matching file under `references/techniques/` |

Follow the repository's approved architecture. This skill supplies design knowledge, not a separate planning process, permission to change architecture or a required review stage.
