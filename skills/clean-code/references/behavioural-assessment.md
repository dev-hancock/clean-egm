# Behavioural assessment and test adequacy

<!-- SPDX-License-Identifier: Apache-2.0 -->

## Contract before implementation

Identify the actor, trigger, promised outcome, observable effects and forbidden outcomes from approved requirements, protocols and affected existing contracts. For refactoring, distinguish behaviour to preserve from new behaviour; inspect a real comparison baseline when equivalence is required. Today's code is not proof of intended policy. Unknown rules are questions, not required obligations.

Give each obligation an ID. Cite its authority and actual source/test locations. Several tests may support one obligation; one test supports several only if its assertions establish each one. Prioritise realistic consequences and change risk rather than a fixed coverage matrix.

## Test the observable outcome

Ask: what realistic broken implementation could still pass? Check setup, stimulus, assertion, resulting state/effect, completion and isolation. A test is inadequate for a promise if it passes when the operation is skipped, an error swallowed, a message duplicated or an assertion never reached. An interaction assertion is appropriate when that interaction itself is a required effect.

For a failure test, establish that the failure was triggered and check the promised error, state and effects. For retries, distinguish repeated attempts from duplicate successful effects. For asynchronous work, wait for the real completion condition, not a guessed sleep. A test double must model the failure or ordering condition that matters. It cannot establish the real dependency's behaviour by itself.

## Choose evidence by guarantee

Use a unit test for a pure rule, an integration test for actual transactional or external behaviour, and a purposeful end-to-end test for a critical journey. A fake can establish the caller's response to a failure. For concurrency identify the shared rule and control the competing operations when possible. Repeated green runs cannot prove absence of races. Source can establish static facts or contradictions; it cannot prove unobserved effects.

## Regression and proportionality

Where possible, compare relevant behaviour before and after and confirm that a regression test detects the faulty version. Attribute findings as introduced, existing or unknown. Do not block on unrelated debt or weaken assertions to pass. A pre-existing problem that violates an explicit current acceptance requirement remains relevant. Recommend the smallest meaningful missing test, including setup, trigger, observable outcome and appropriate test level. Do not expand the task to fix unrelated issues.
