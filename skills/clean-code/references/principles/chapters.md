# Chapter references

Apply the normative CC rules and exceptions in [the skill](../../SKILL.md), and applicable clean-design rules. Diagnostic evidence thresholds explain heuristic findings; they do not waive a directly observed standards violation. New/affected code must comply unless justified; historical debt is scoped separately.


| Chapter | Review concern | Supporting guidance |
| --- | --- | --- |
| 1 | Quality as understandable, dependable code that remains economical to change | [Design](../../../clean-design/references/design.md), [readability](../readability.md) |
| 2 | Intent and precision in names | [Readability](../readability.md) |
| 3 | Function responsibility, abstraction level and effects | [Readability](../readability.md) |
| 4 | Comments that remain useful and accurate | [Readability](../readability.md) |
| 5 | Layout that helps navigation and comprehension | [Readability](../readability.md) |
| 6 | Behavioural abstractions versus intentional data structures | [Design](../../../clean-design/references/design.md) |
| 7 | Clear failure semantics and error paths | [Reliability](../reliability.md) |
| 8 | Consumer-facing boundaries around external dependencies | Architecture (applicable repository or separately installed architecture guidance) |
| 9 | Readable, focused and dependable tests | [Testing](../testing.md) |
| 10 | Cohesion, responsibility and dependency design | [Design](../../../clean-design/references/design.md) |
| 11 | Construction, composition and system concerns | Architecture (applicable repository or separately installed architecture guidance) |
| 12 | Tested behaviour, expression, duplication and unnecessary structure | [Emergent design](../../../clean-design/references/emergent-design.md) |
| 13 | Shared state, coordination and concurrency testing | [Concurrency](../concurrency.md) |
| 14 | Incremental refinement of an existing implementation while preserving behaviour | [Refactoring smells](../refactoring-smells.md), [verification](../verification.md) |
| 15 | Evidence-led cleanup of framework code and its tests | [Testing](../testing.md), [verification](../verification.md) |
| 16 | Cohesion, coupling and improving an implementation through justified changes | [Abstraction decisions](../../../clean-design/references/abstraction-decisions.md), [emergent design](../../../clean-design/references/emergent-design.md) |
| 17 | Diagnostic heuristics across code and tests | [All coded entries](index.md); [review gates](../review-gates.md) provide concise questions |

Chapters 14-16 are case studies, not additional identifier families or permission to repeat their refactorings mechanically. The expanded concurrency discussion in Appendix A is supported by [concurrency guidance](../concurrency.md).