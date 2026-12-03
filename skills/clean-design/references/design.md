# Objects, data, cohesion and class design

Apply the normative CD rules and exceptions in [the skill](../SKILL.md), and applicable clean-code rules. These techniques are not automatic transformations or exemptions from standards. A directly observed rule violation does not require a runtime defect.

## Objects and data serve different purposes

- An object owns state and the operations that protect its rules. A data structure communicates values. Do not force every record into a behavioural class or hierarchy.
- Ask whether a caller can bypass a rule by changing exposed state. Private fields with unrestricted setters do not necessarily protect anything. A read-only view may still reflect changes to shared mutable data.
- Avoid reaching deep into another object's internals to make its decisions. Reading intentional data is not automatically a design violation. Choose the representation that fits the consumer and language.

## Cohesion and reasons to change

1. Before coding, identify who owns the rule, state, dependency and effect. If one class would change for unrelated reasons, separate those responsibilities, even with one implementation each, unless a specific CD exception applies.
2. Keep related state and rules together. Expose only the operations consumers need. Represent states and transitions clearly; do not add a state-machine framework just to remove flags.
3. Prefer composition to inheritance. A subtype must behave as its consumers expect, not merely reuse code. Make dependencies visible and separate construction from ordinary use. A parameter bag does not fix excessive dependencies.

## Dependency and extension principles

- Give consumers a contract that matches what they actually need. Do not make an interface for every class or a method for every possible variant.
- Support existing or explicitly approved future variations. Do not invent a plugin system for imagined providers. Protect real architecture boundaries even when their current implementation is thin.
- Use abstractions when they protect a meaningful contract or reduce costly dependence on changing details. The name of a pattern does not establish that benefit.

## Design review

Identify consumers, ownership, failure and lifecycle rules. Compare the simplest complete design with alternatives. Consider actual data sizes, repeated queries, external calls and resource limits. Use diagrams only if they explain a meaningful interaction better than prose. See [abstraction decisions](abstraction-decisions.md) for concrete tests of extra structure, and the matching smell reference for a specific problem. Follow approved architecture; apply CD-01–CD-10; do not prescribe layers or a fixed number of classes.
