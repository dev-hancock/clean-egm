# Worked example — proportionate acceptance

<!-- SPDX-License-Identifier: Apache-2.0 -->

Illustrative evidence and outcomes only; no real tests have been run.

## Assignment

Verify a refactoring of an order cancellation operation. The accepted contract requires: reject unknown order IDs without changing state; cancel a known pending order and persist the cancelled state; publish a cancellation notification only after persistence succeeds. No new product behaviour is authorised. The original and changed snapshots are available. The user permits source inspection but not executing tests.

| ID | Obligation | Evidence observed | Status |
| --- | --- | --- | --- |
| B1 | Unknown ID does not change state | Both source snapshots return before any write on the unknown-ID branch; local test asserts no save. This establishes the scoped source-level no-write decision, but not an executed test. | met for the source-level decision |
| B2 | Cancelled state is persisted | Source invokes persistence; existing test only asserts the returned success value. No valid persistence execution evidence. | unverified |
| B3 | Notify only after successful persistence | Changed source awaits the successful-save path before notification; test for failed save asserts an error but not absence of notification. Real persistence and failure outcomes remain unverified. | unverified |

## Assessment versus acceptance

In source-only assessment mode, return the statuses above, explain the evidence gaps and give focused scenarios: assert the stored cancelled state in a controlled persistence test; force a persistence failure and assert no notification; verify successful persistence precedes the observable notification. Do not label the implementation defective merely because execution is prohibited. No acceptance verdict is assessed.

If the same assignment explicitly requests behavioural acceptance, the verdict is **Blocked**: B2 and B3 require evidence that is not available. Do not report Changes required merely because required tests cannot be run. A new passing suite with unrelated tests or zero discovery would not change the verdict.

If source instead shows notification occurs before the awaited persistence succeeds, and that order is unambiguous under the contract, B3 is **unmet**. That is a confirmed source-established behavioural contradiction, not just a missing test; acceptance is **Changes required** even without execution. Report the relevant ordering, consequence, and the focused regression scenario. Do not make the correction as QA.

If appropriate independent local checks later establish all three obligations on the same current snapshot, all required checks are complete, and no other blocker remains, the scoped behavioural verdict may be **Pass**. A passing verdict does not assert that every schedule or external system has been tested, that code is maintainable, or that a release is authorised. An unrelated naming preference or pre-existing unrelated test gap does not invalidate this scoped conclusion.
