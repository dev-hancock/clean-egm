---
name: clean-design
description: 'Design, write, extend, refactor and review software structure. Enforce cohesive responsibility allocation, SOLID, encapsulation, invariants, meaningful types, object and data modelling, low coupling, simplicity, code smell prevention and design quality. Apply before creating or changing source code.'
argument-hint: 'responsibility, object model, abstraction, smell or refactoring'
---

# Clean Design

Produce the simplest complete design that expresses existing concepts, owns its rules and makes required behaviour easy to understand and change. Maintainability and design quality are independent of passing tests.

## Scope and authority

- Apply CD rules prospectively to new types and new functionality, including extensions to existing software. Apply them to affected existing structure within authorised scope. Do not impose speculative migrations or redesign unrelated code.
- A narrow production repair may retain historical debt for a concrete safety or compatibility reason; do not create or worsen violations without justification.
- During a review assess the requested source, even with unknown history; report violations independently of whether correction is authorised. Distinguish new/changed, historical and unknown provenance.
- Follow controlling repository policy, explicit user requirements, external contracts and approved architecture. Identify conflicts rather than assuming existing code is the standard. The CD rules are normative skill standards; supporting references and smell catalogues explain remedies, not waivers.
- Discover clean-code for function-level rules, the language skill for semantics, and clean-architecture for cross-component boundaries by name if installed separately. This skill owns local design and not workflow.

## Mandatory design standards

| Rule | Requirement |
| --- | --- |
| CD-01 | Give every class/module a cohesive responsibility and every rule a clear owner. Separate independent reasons to change; do not justify mixed responsibilities by giving them one broad label. |
| CD-02 | Locate behaviour with its associated concept and invariants. Do not make callers or procedural services repeatedly interpret a passive object's internal representation. Use pure functions or modules where that is the more cohesive owner. |
| CD-03 | Encapsulate invariants through construction and meaningful operations. Restrict mutation and representation exposure. Private/internal access or immutable properties alone do not establish encapsulation. |
| CD-04 | Prevent contradictory and invalid internal states where practical. Distinguish legitimate unvalidated boundary input from validated representations. Validate at the owning boundary; do not repeatedly trust or reconstruct the same invariant. |
| CD-05 | Represent meaningful constrained concepts, type codes and units with expressive types or existing equivalents. Translate raw external representations at the boundary. Centralise classification and conversion knowledge. Do not wrap every primitive. |
| CD-06 | Model data clumps as cohesive values when fields have a shared meaning, invariant or lifecycle. Derive dependent facts instead of storing independent copies. Do not group unrelated dependencies to conceal excessive parameters. |
| CD-07 | Hide information that consumers do not need; expose meaningful operations and intentional data contracts. Minimise dependency on other components' internal representation and implementation details. |
| CD-08 | Use composition, narrow contracts and explicit dependencies. Protect genuine boundaries, obey substitutability and avoid needless coupling, cycles and shared mutable state. Separate construction from use when necessary. |
| CD-09 | Eliminate unnecessary mechanisms before decomposing them. Use sufficient language, standard-library, framework or existing project capabilities directly. Retain or implement custom mechanisms only for a concrete unmet requirement. Add types and boundaries only for meaningful present-day responsibilities, concepts or constraints. Remove unnecessary forwarding and duplicated rules. |
| CD-10 | Keep each handwritten class or cohesive module at or below 200 nonblank, non-comment source lines without justification; target 100. Count declarations and bodies including members; ignore formatting-only braces and count a partial type across its relevant parts. Do not split files or move code mechanically to game the limit. Assess cohesion regardless of size. |

## CD-09 — necessity and whole-design simplicity

- Before writing or restructuring a mechanism, identify the required behaviour and guarantees independently of the current implementation. Check existing capabilities first; do not assume the current algorithm, pattern or type structure is a requirement.
- Prefer, in order: eliminate unnecessary work; use an existing capability directly; add only the necessary adaptation or policy; implement custom machinery only for an established gap. Check the actual dependency/version and contract, including failure semantics, performance/resource constraints and security. Do not add a dependency or change a contract without authority.
- Before extracting a class or state holder, identify the responsibility, invariant or abstraction it owns. Do not introduce builders, context bags, wrappers, state carriers or forwarding types merely to satisfy CC-10/CD-10. Compare the entire solution, including dependencies, state, call paths, duplication and navigation, not just individual file or method size.
- Meet the complexity limits with meaningful design. If a smaller compliant alternative would increase overall complexity or violate a required guarantee, establish a specific exception under the existing policy. Neither numeric compliance nor fewer files alone proves simplicity.
- For review and refactoring, challenge unnecessary custom mechanisms and the suitability of the underlying approach before recommending decomposition. Preserve required observable behaviour; report an unverified alternative as a candidate, not a confirmed equivalent.

## Objects versus data

Use passive DTOs, wire records, query results and immutable projections deliberately when they communicate data and do not own behavioural invariants. A parser's intermediate representation may be intentionally incomplete. Once a representation claims to be validated, prevent avoidable contradictory states and give its existing interpretation rules an authoritative owner. A single caller or an assembly-private type does not waive these rules. A named enum, private helper or cohesive value is not a speculative architecture.

## Exceptions

Identify the rule, exact location, constraint and why a compliant alternative is worse or would violate a contract. Examples: fixed wire/storage shape, framework activation, atomic aggregate invariant that cannot be split safely, exhaustive data-driven table, generated code, or evidenced performance/lifetime constraints. Preserve required behaviour and narrow the exception.

Passing tests, no current invalid construction, an internal constructor, one existing implementation, a broad description of purpose or a hypothetical cost of an extra type are not sufficient. A concrete local type or method needs only a meaningful present-day purpose; do not require reuse or multiple consumers. Do not add an interface, service or layer just to satisfy a metric. Report material exceptions in the normal result without creating a separate artifact.

## Apply before writing code

1. Identify actual concepts, consumers, change drivers, invariants, state and external effects. Assign each rule and effect an owner before creating types or extending existing ones.
2. Apply CD-09 first: choose the simplest complete mechanism from existing capabilities and required custom policy. Then design within CD-01–CD-10 and clean-code limits. Use the smallest meaningful representation and direct concrete implementations unless a real boundary warrants indirection.
3. Validate the resulting structure from its callers. Verify that knowledge has not been duplicated, representation leaked, complexity displaced or behaviour changed. Correct unjustified violations in new and affected code before completion. Preserve external contracts and run relevant permitted checks.

## Apply when reviewing

Assess necessity and whole-design simplicity under CD-09 before examining local structure. Inspect actual ownership and state constraints, not merely type names, access modifiers or whether code works. For a general design review, assess every applicable CD rule and immediate collaborators needed to establish evidence; do not stop after the first violation. Respect explicitly focused review scope. A confirmed rule violation without an applicable exception is a design-quality finding; do not demand a current production defect. Explain the maintenance/comprehension impact. For material concerns compare a realistic simpler representation or allocation of responsibility; show illustrative code where useful. Do not use artificial alternatives (such as adding an unnecessary service) to justify retention. For review classifications use clean-code's review standards, not a second severity system. Respect scope and do not edit during a read-only review.

## Examples

Avoid a validated record carrying an integer type code, an independently stored numeric flag and multiple unrelated copies of classification logic. Translate the code into a meaningful internal type, validate the external flag once and derive the numeric classification from that type. Keep a passive external DTO if the wire format requires it. Do not introduce a hierarchy, DI or service just to name the concept. See [representation and ownership examples](examples/standards.md).

## Load relevant supporting knowledge

| Concern | Reference |
| --- | --- |
| Class responsibility, objects and data | [Class design](references/design.md) |
| Meaningful local decomposition versus architectural indirection | [Abstraction decisions](references/abstraction-decisions.md) |
| Preventing structural problems | [Preventative design](references/preventative-design.md), [SOLID](references/solid.md) |
| Existing code improvement and verification | [Refactoring decisions](references/refactoring-decisions.md), [Verification](references/verification.md), [Emergent design](references/emergent-design.md) |
| Smell-specific diagnosis | Matching file in `references/smells/`, [Additional diagnostics](references/additional-diagnostics.md) |
| Refactoring techniques | Matching file in `references/techniques/` |
| Concrete alternatives | [Standards examples](examples/standards.md), [Meaningful abstraction](examples/meaningful-abstraction.md), [Unnecessary abstraction](examples/unnecessary-abstraction.md), [Design decisions](examples/design-decisions.md) |

Load only relevant references. These core standards always apply. This skill supplies design requirements and techniques, not planning artifacts, architecture approval or an additional review workflow.
