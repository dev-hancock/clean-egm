# Tests as specifications and design feedback

## Test from behaviour, not implementation

- Identify the expected outcome, invalid inputs, boundaries and relevant failure cases. A test must be able to expose a defect; executing a method is not enough.
- Arrange the necessary inputs, perform the operation and assert observable results. Use multiple assertions if they establish one outcome. Check state and external effects where promised, not just `does not throw`.
- Make tests repeatable, independent, readable and self-checking. Control time and dependencies; clean up shared resources. A regression test should fail against the faulty version when practical and pass after the fix.
- Do not weaken assertions, disable tests or create interfaces solely to mock every method. Excessive mock setup can reveal a difficult design.

## Select the right test level

- Pure calculation or rule: a focused unit test.
- Real storage, transport or external contract: an integration or contract test that can establish that guarantee. A substitute tests the caller's response, not the real system.
- Critical complete journeys: a small number of purposeful end-to-end tests. Do not use expensive tests for every branch.
- For asynchronous work, establish the promised ordering, cancellation, failure and completion. Wait for the actual observable condition rather than guessing with a sleep.

## Repository and language conventions

Use the existing test framework, assertions and naming. Name the situation and expected outcome. Prefer actual domain objects and small fakes where suitable. Avoid shared mutable fixtures, nondeterministic ordering and network dependencies in unit tests. Do not install another library for style. Test risk-significant invariants, not every theoretical permutation.

## Before declaring success

Check that the intended tests were discovered and executed. Distinguish new, existing, skipped and blocked tests. Follow the [verification loop](verification.md#verification-loop) and establish the tested snapshot. Review whether a realistic broken implementation could still pass the assertions. A green run or a coverage number alone does not establish the intended behaviour.

## CRAP analysis

CRAP (Change Risk Anti-Patterns) combines method cyclomatic complexity, `C`, with coverage, `c`, expressed as a fraction from 0 to 1:

```text
CRAP = C^2 * (1 - c)^3 + C
```

This is a modern risk metric, not a rule defined by Clean Code. State the tool's coverage basis and complexity definition. A report lacking method complexity or coverage cannot establish a score. The alternative `C * (1 - c)^2` is not standard CRAP.

| Score | Meaning |
| --- | --- |
| < 5 | Low risk |
| 5-30 inclusive | Medium risk |
| > 30 | High risk |

- Prioritise tests for changed high-complexity methods with uncovered meaningful branches, not easy lines that merely raise an average. Consider consequence and change frequency alongside the score.
- Reduce test debt when touching existing code: add behavioural/failure-path evidence and simplify logic where practical. Do not demand cleanup of unrelated historical debt.
- Verify observable outcomes; execution alone cannot establish assertion quality. A low score does not waive tests for an important invariant or boundary.
- Use actual repository policy for numeric coverage targets and gates; this skill sets none. Use [coverage verification](verification.md#coverage-verification) to establish the evidence without selecting collection tools.
- Prefer tests, simpler conditions, reduced branching and cohesive extraction. CRAP alone does not justify architectural rewrites or new abstractions.

### Calculation examples

These are illustrative inputs, not executed measurements or acceptance thresholds.

| Method / scenario | Complexity | Coverage | CRAP | Interpretation |
| --- | --- | --- | --- | --- |
| Parser before error-path tests | 10 | 50% | 22.5 | Inspect uncovered behaviour. |
| Formatter before boundary tests | 12 | 40% | 43.104 | Prioritise meaningful additional tests. |
| Formatter after boundary tests | 12 | 80% | 13.152 | Reduced metric risk does not prove assertion quality. |
| Simple conversion with no execution evidence | 2 | 0% | 6 | Low complexity does not establish correctness. |
| Fully exercised branching method | 30 | 100% | 30 | Remaining complexity still merits investigation. |

These examples apply to any language with comparable method-level measurements. Record a formal hotspot assessment using the active workflow’s reporting contract.
