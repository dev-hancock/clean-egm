# Evidence validity and scoped acceptance

<!-- SPDX-License-Identifier: Apache-2.0 -->

## Evidence types

- **Source inspection:** establishes static relationships, explicit policy and source contradictions; it cannot prove unseen runtime effects, timing or absence of races.
- **Test design inspection:** shows what the actual assertions would establish if the test ran. It is not an executed result.
- **Supplied execution evidence:** record its origin and use it only when the command, result, source snapshot, relevant configuration, dependencies and environment match the required guarantee. Do not call it independently executed.
- **Independent execution:** record the actual command, outcome, intended selection, discovery/execution counts and limitations. A build is not a test run; zero discovery or skipped checks do not establish behaviour. Investigate failures before calling them product defects.

Before executing checks, follow Clean Code's verification reference. Build compiled artifacts from the assessed snapshot or prove their freshness before testing. A later build cannot validate an earlier execution. Unknown or stale provenance is unverified, not automatically a defect. Recheck evidence invalidated by changed inputs. Use approved isolated resources and do not install or provision dependencies without authority. Do not rerun unchanged checks merely to produce a report unless policy or independence requires it.

## Obligation status

Mark an obligation **met** when evidence is sufficient, **unmet** when concrete evidence contradicts it, or **unverified** when evidence is insufficient, missing, stale or conflicting. Distinguish a requirement from an inferred risk and a test gap from a proven defect. Explain the triggering condition and the missing evidence. A source-only assessment can prove static facts, not all runtime guarantees.

## Verdict (acceptance mode only)

| Verdict | Condition |
| --- | --- |
| Pass | All required in-scope obligations are met by appropriate evidence, required verification completed, and no unresolved blocking finding. Scope and limitations are explicit. |
| Changes required | At least one confirmed in-scope blocking contradiction to a required behaviour or explicit acceptance requirement, even if other evidence is missing. Record additional unverified obligations. |
| Blocked | No confirmed blocking contradiction has been established, but required evidence, authority, baseline, prerequisite or execution is missing or invalid, preventing Pass. |

Optional improvements, unconfirmed hypotheses and unrelated historical issues do not independently require changes. A material unverified required guarantee prevents Pass; label it as an evidence blocker rather than a proven defect. A confirmed defect within scope may block behavioural acceptance even with an otherwise green suite. For engineering-quality acceptance, unresolved normative CC/CD violations in new or affected code require correction or a justified exception; do not use behavioural Pass as structural approval. Do not set blanket numeric coverage thresholds: use approved project policy, relevant change risk and the actual strength of assertions.

Assessment mode deliberately provides no overall acceptance verdict. Acceptance Pass is a scoped behavioural conclusion, not structural peer approval, proof of total correctness, permission to deploy or human release authorisation. Preserve unresolved uncertainty and distinguish a report that was delivered from a behaviour that was established.
