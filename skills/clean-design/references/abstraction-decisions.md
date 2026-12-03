# Responsibility separation and abstraction decisions

Apply the normative CD rules and exceptions in [the skill](../SKILL.md), and applicable clean-code rules. These techniques are not automatic transformations or exemptions from standards. A directly observed rule violation does not require a runtime defect.

## Separate change drivers; justify indirection

First ask: what does this class own? Which rule, state, external effect or lifetime would cause it to change? If unrelated concerns share an owner only because it was convenient, separate them. A concrete class or module can be enough.

Then ask a different question: does that owner need an interface, factory or extra layer? Add one if it protects a real boundary, makes an actual dependency easier to change or supports an approved variation. Do not require two implementations, but do not invent future consumers. Preserve genuine existing boundaries. SOLID is a set of trade-offs, not a target number of types.

## Deterministic transformations

- Keep trivial projections inline. Use a named private function for a small local transformation. When mapping nested objects/collections or converting several representations, consider a feature-local mapper.
- Name it for its result. Keep it near the feature that owns the destination. Prefer a pure function or stateless module where no state or dependencies are needed.
- A deterministic transformation returns a result from its inputs. Do not add I/O, service lookup, hidden mutation or unrelated business decisions. Keep business rules with their owner; output-specific filtering and formatting may belong to the mapper.
- Do not add dependency registration, interfaces, factories, base classes or mapping packages solely to name a transformation. Preserve null/unknown values, filtering, order, errors, dependency direction and query execution location.

## Existing capabilities and design justification

1. Establish required behaviour independently of the existing mechanism. Before choosing decomposition or custom code, check language, standard library, framework and existing dependencies for a sufficient capability. Verify actual version, failure, resource and lifetime semantics rather than assuming equivalence.
2. Identify the concrete gap: missing required behaviour, ownership, safety, a concrete comprehension/invariant problem or a credible failure. Do not build stronger guarantees just because they sound useful.
3. Prefer eliminating unnecessary work or using the existing capability directly. Add an adapter only for a concrete gap or meaningful boundary; create a custom mechanism only for an unmet requirement. Compare total code, concepts, mutable state, coupling, call-path depth and verification cost. Do not recreate a library or remove a boundary that protects policy merely because the library can perform the underlying call.

## Worked mechanism comparison

Avoid hand-writing property dispatch, token traversal and a collection of parser-state types for a fixed structured-data contract when the installed serializer can enforce the required schema and expose the needed values. Model the wire contract, delegate syntax and shape handling to the serializer, and implement only remaining protocol validation and selection. Check required/unknown/duplicate fields, null versus missing, ordering of errors, resource limits and compatibility; a streaming parser may still be justified for an unmet guarantee. Do not assume deserialization is equivalent without evidence. The same rule applies to scheduling, retries, persistence, caching, cryptography and other established capabilities: use sufficient existing mechanisms, not speculative replacements or needless wrappers.

## Local operations versus architectural boundaries

A private helper names a local concept. It does not need multiple callers or an independently changing reason. An interface, layer or new service adds a larger dependency cost and needs stronger justification. Compare the complete caller and helper, including effect order and failure behaviour. See Clean Code's reading-flow guidance.

## Worked examples

Compare [meaningful abstraction](../examples/meaningful-abstraction.md) and [unnecessary abstraction](../examples/unnecessary-abstraction.md). Use the examples for judgement, not a prescribed shape.

## Decision procedure

1. Identify the responsibility, rule or failure that needs an owner.
2. Find existing code and framework capabilities. Compare the smallest complete alternatives.
3. For an extra boundary, name its actual consumers, dependency or lifetime and the cost of maintaining it. For a local extraction, explain what becomes easier to read.
4. Preserve agreed architecture and contracts. Record consequential choices through the active planning workflow; ordinary private methods need no decision document.

## Evidence supporting separation or abstraction

Different reasons to change; distinct state, security, failure or cancellation rules; a real I/O or trust boundary; a stable consumer contract with actual or approved variation; independent testing made materially harder by intertwined concerns; or one shared rule that must remain consistent.

## Warning signs

- A class combines unrelated scheduling, parsing, persistence and I/O. A forwarding manager owns nothing. A factory just calls one constructor with no meaningful construction policy.
- Interfaces exist for symmetry or mocking alone. A generic framework, reflection layer or hierarchy abstracts one case with no need. A mapper copies identical fields without a real boundary.
- New types create circular ownership, hide dependencies or force consumers through extra files to understand simple behaviour. Gaming the CC-10/CD-10 limits replaces reasoning; apply the actual limits and justify deviations. Defensive machinery promises guarantees no consumer requires.

## Assess the resulting structure

Read the complete solution from the consumer. Compare the mechanism and overall complexity with the simplest viable alternative, not only individual type sizes. Each new helper or type must have a meaningful purpose. Reject parameter bags, state holders and forwarding chains created only to move complexity out of a measured scope. Can the owner of each rule be found? Can unnecessary forwarding be removed without merging distinct responsibilities? What additional code and maintenance does the boundary require? Does the design meet the actual requirements, including failure and resource limits?

## Quality check during implementation

Apply CD-01–CD-10 before first implementation. Fix unjustified violations within the authorised change before handoff. Stop when the chosen form is clear, correct and proportionate; do not create a ritual refactoring phase.

## Anti-gaming

A pattern name, SOLID acronym, small class or high interface count is not evidence. Cite real code, consumers, requirements and trade-offs. Uncertain evidence is a question, not permission to invent architecture.
