# Continuous Lite

**Core Mandate:** Complete the authorized assignment, verify it, and obtain a
fresh independent review. Do not make the user coordinate routine transitions.
Use the existing Lite phases, not a separate delivery workflow.

**Completion invariant:** An independent diff review is not independent
acceptance. For consequential changes and approved work-item phases,
acceptance is mandatory unless explicitly restricted by the owner. A missing,
failed or stale acceptance result blocks successful completion. Follow Section 5
before any completion summary or terminal task-status update.

## 1. Bind the assignment

Use Continuous only for a direct modifying instruction with settled intent,
including a follow-up refactor. A request to investigate or review alone does
not authorize edits. If requirements, architectural decisions or scope are
materially unresolved, stop for the owner or use the appropriate design skill.
Do not escalate merely because several files change. Preserve explicit manual
mode and review-only restrictions.

Reuse the exact session only for a continuation of its active assignment or
handoff from its approved design/work item. A new assignment after completion
gets a new UUID even in the same conversation. Do not overwrite an earlier
checklist or inherit its approval. Apply Session Artifacts and Artifact Handover
once; create parent directories before writing. Do not scan other sessions.

Read Section 1 for grounding and Section 2A for the checklist, skipping their
routine command pauses. Keep the checklist minimal: intent, scope and relevant
requirements, exclusions, authorized phases (if any), test obligations, mode,
baseline, current phase, correction count (initially zero), and status. Record
these in `execution/checklist.md` before edits so continuation survives context
loss. Record the acceptance obligation as `Required`, `Not required` (with
reason), or `Restricted by owner` (with the explicit restriction). Default to
`Required` for approved work-item phases or changes affecting behavioural
guarantees, persistence, concurrency, security, external contracts or safety.
Startup ordering, migrations, leases and shutdown lifetime are examples.
If uncertain, retain `Required` until resolved. Record source review and
acceptance as separate pending checklist items when required; never combine
them into a single review item. Reassess against the actual changes after
implementation; a newly discovered obligation must be added.
Capture actual pre-task contents for overlapping dirty targets, not just
HEAD; preserve unrelated staged, unstaged and untracked changes. Extend the
baseline before editing a newly discovered in-scope target. Do not commit/stage
merely to capture evidence. If a pending explicit owner gate exists, halt.

## 2. Execute and verify

Proceed from Section 2A to Section 3 without routine approval when the direct
request already authorizes the complete scope. An explicit approved work item
is the design: execute only the authorized phases, in dependency order. Respect
any phase-specific verification or acceptance gate in that work item. Do not
redraft or reopen design review. For an ad-hoc assignment, use the original
Section 2A risk criteria to identify consequential uncertainties; resolve them
before edits, not by inventing decisions. An extra pre-implementation reviewer
is not mandatory for a settled bounded change; honor a requested spec review.

Implement, run relevant checks and record actual commands, exit codes, counts,
limitations and current task snapshot. Follow Section 3's escalation for failed
or stalled self-repair. Do not weaken tests. Verification is not independent
review. If no source or document changes were made, report no changes and do not
invent a diff. Otherwise proceed directly to Section 4; a build/test summary is
not a completion gate.

## 3. Review the completed assignment

Use Section 4, one fresh write-capable contextual Goldfish, and a new exclusive
`execution/<round>/review.md` path. Review the complete task diff against the
recorded baseline (including all task edits and tests), not each intermediate
file edit. Pass requirements and evidence paths, not authorial rationale. The
worker investigates; the Elephant reads the report once. No Synthesizer, named
persona discovery, full-codebase investigation or inline fallback. Do not
pretend missing evidence or missing delegation is a pass.

Apply the existing diff rubric including successive refinement and test adequacy.
Bind each report to the reviewed snapshot. Check that task source/test contents
remain unchanged before treating a report as current. If other work overlaps
the reviewed scope, stop rather than silently include it.

## 4. Resolve and converge

Use Section 5 Steps 1 and 3 for triage. Retain original finding IDs, severity,
uncertainty, evidence and dispositions in the checklist (or its owned
resolution artifact). Do not repeat the entire investigation. Fix concrete
material defects or justified simplifications within authorized scope; record
why a nonmaterial suggestion is deferred or a claim demonstrably incorrect.
Do not silently downgrade a material finding, waive an acceptance obligation,
or decide a contested consequential finding on the owner's behalf. Ask only
when that decision, a real blocker or a scope change requires the owner.

For corrections, increment the recorded correction count before edits; update
the checklist and use Section 3, then a fresh Section 4 review of the complete
current task diff, preserving the original baseline. Reverify affected behaviour
and do not reuse stale evidence. Maximum two post-review correction rounds
shared across review and acceptance. One targeted artifact repair under the
shared handover rule is not a source correction. If still material, incomplete,
blocked or no progress, halt and report the remaining findings. Do not restart
or extend the budget automatically.

## 5. Acceptance and completion

After a clean diff review or resolution of all material findings, read the
Independent Acceptance Gate in `resolution.md`. Reopen the active checklist
and compare the acceptance classification with the actual final task diff.
Do not downgrade a required obligation because the Builder's tests passed,
the diff reviewer returned LGTM, or the change was described as a refactor.

Use Section 5's Independent Acceptance Gate for every approved work-item phase
(or batch explicitly permitted by the work item), or for a change affecting
behavioural guarantees, persistence, concurrency, security, external contracts
or safety, or where independent runtime acceptance was requested. It requires
a fresh acceptance worker, current reviewed snapshot and recorded actual
verification. Apply the shared correction budget to a concrete in-scope failure;
stop on missing evidence or unverified obligations. Never mark a work item
complete without the required acceptance. Preserve explicit project progress
publication authorization.

For a routine behaviour-preserving change with no such obligation, the one
independent diff review plus the Builder's recorded successful verification and
reviewer's test-adequacy assessment suffices. Do not call this independent runtime
acceptance or report ACCEPTED. Do not start another Goldfish just to repeat tests.
If a review-only or implementation-only restriction was explicit, preserve it.

### Mandatory terminal check

If required acceptance lacks a current report or outstanding invocation,
dispatch a separate fresh Goldfish Acceptance
Reviewer with the acceptance contract and its own new
`execution/<round>/acceptance.md` path. The worker must independently execute
applicable authorized checks against the reviewed snapshot and record observed
results. Do not instruct it to perform source review only. A second diff or
comparative review, a Builder test summary, an absent report or a reviewer
assertion without observed evidence is not acceptance.

Before marking complete or returning a successful completion summary, verify
all of the following against the active checklist and authoritative reports:

- Current task snapshot has successful required Builder verification.
- Current independent diff review is complete with no unresolved material
  findings.
- Acceptance obligation is explicitly classified and justified.
- If required, a separate current acceptance report has a successful verdict
  and covers all applicable required checks with independent evidence.
- If explicitly restricted by the owner, report the omitted stage and do not
  claim acceptance or publish accepted work-item progress.

If required acceptance is pending, dispatch it now or consume its outstanding
result; do not halt for routine approval.
If unavailable, incomplete, stale or failed without an authorized
correction path, mark the task blocked/incomplete and report the missing
obligation. Preserve the existing shared two-correction budget. Do not close
on an LGTM alone, or mark a required acceptance item as not applicable to
bypass this check. After corrections reverify, re-review and obtain fresh
required acceptance for the final snapshot.

Only after these checks pass may the checklist be marked complete and
allowed project progress published. Return concise BLUF, tests and
limitations, remaining findings and authoritative artifact links (both
review and acceptance when required). Halt. A new modifying request starts
a new assignment and must itself be independently reviewed.
