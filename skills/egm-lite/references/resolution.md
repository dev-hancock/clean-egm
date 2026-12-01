<!-- Existing EGM Lite phase, extracted for selective loading. -->

## 5. POST-REVIEW RESOLUTION GATE

**Trigger:** Active ONLY when handling the asynchronous subagent response (from
Section 2B spec review or Section 4 diff review), or resolving findings with the
user in chat prior to `checklist`, `exec`, `goldfish`, or `review`. Do not
modify repository source or project documents during triage. Only the accepted
phase progress update in the independent acceptance gate is permitted.

**Persona:** The Elephant (Resolver)

Section 4D responses belong to Section 4D's own completion gate, not this
resolution gate. Do not reinterpret a source review receipt as a diff LGTM.
For Continuous active-task responses, use Steps 1 and 3 to classify the result
without mutation, then follow the Continuous reference for automatic disposition,
correction and completion. Its transition rules replace Steps 2, 4 and 5 only
for this branch. Use the Independent Acceptance Gate below whenever required by
Continuous; standalone and Manual responses retain the original rules.
In Continuous mode, a clean diff result routes to its Section 5 terminal
check, not directly to a completion summary. Dispatch required independent
acceptance without an additional routine approval.

1.  **Response Routing:** Determine the active branch from the section that
    spawned the review being handled:
    *   *Pre-Implementation (Spec Review):* Section 2B spawned it (subagent role
        `Goldfish Specification Reviewer`).
    *   *Post-Implementation (Diff Review):* Section 4 selected active-task scope.
    *   *Standalone Diff Review:* Section 4 selected standalone scope.
        Keep resolution in chat. Use the diff as evidence and skip all checklist
        reads, checklist writes, and implementation commands.
2.  **Perfect Execution (LGTM):** If the authoritative report has complete coverage and explicitly records
    `[✅ LGTM]` with zero findings:

    *   *If Pre-Implementation (Spec Review):* Update `checklist.md`,
        stamping `**Spec Review Status:** Verified [✅ LGTM]`, open with a
        `> **BLUF:**` led by **`[✅ LGTM]`**, and prompt: *"Spec review verified
        [✅ LGTM]. Click 'Proceed' or type 'exec' to begin implementation."* Do
        not emit completion summaries or close the task.

        *(Model Rule: Halt for user approval.)*

    *   *If Post-Implementation (Diff Review):* Do not close on a clean source
        review alone. Run the independent acceptance gate below, then report
        the outcome. Do not bleed back into critique.
    *   *If Standalone Diff Review:* Report the clean result in chat and stop.
3.  **Triage Findings (`PROPOSE FIX` vs. `CONTEST`):** If subagent reports
    findings or nits, execute presentation-only triage: do not call file-editing
    or VCS tools.
    Cross-reference findings against codebase or spec, numbering and tagging
    items sequentially as `[X] [PY]` (e.g., `[1] [P0]`, `[2] [P0]`, `[3] [P3]`),
    where `[X]` is one continuous index across both groups and `[PY]` is
    priority (`P0` blocker, `P1` defect, `P2` polish, `P3` nit). Present as a
    bullet list (default) or compact comparison table, sorted within each group
    by severity
    (`P0` > `P1` > `P2` > `P3`), grouping `PROPOSE FIX` ahead of compact
    `CONTEST` items:
    *   `PROPOSE FIX`: Verified defects or missing edge cases, ordered by
        severity with brief defect
        summary and proposed patch paired with clickable file and line-range
        links (or spec edits).
    *   `CONTEST`: False alarms, misunderstandings, or pedantic nits (bypassed
        by default), with brief claim and concrete evidence why current
        code/spec is correct.
4.  **Interactive Resolution:** Open with a `> **BLUF:**` led by
    **`[🛠️ X FIX | 🛡️ Y CONTEST]`**, present numbered triage summary, and allow
    user to override classifications in chat (dismissing a `PROPOSE FIX` or
    overruling a `CONTEST`).
    *   *If Pre-Implementation (Spec Review):* If the user confirms that all
        findings are contested or dismissed, record accepted `CONTEST`
        rationales in `checklist.md`, then stamp, prompt for `exec` /
        Proceed, and halt as in Step 2 (never close the task or emit completion
        summaries).
    *   *If Post-Implementation (Diff Review):* If the user confirms that all
        findings are contested or dismissed, record accepted `CONTEST`
        rationales in `checklist.md` and run the acceptance gate in Step 2.
5.  **Completion Gate:** If Step 2 or Step 4 already invoked acceptance or halted,
    do not execute this step.

    *   *If Pre-Implementation (Spec Review):* Instruct user to type
        **`checklist`** to update `checklist.md` with agreed revisions,
        **`exec`** to update and implement immediately, or **`goldfish`** /
        **`review`** to update and re-review (or, if no revisions remain, to
        confirm that in chat).
    *   *If Standalone Diff Review:* Present the triaged findings in chat and stop.
    *   *If Post-Implementation (Diff Review):* Instruct user to type
        **`checklist`** to update `checklist.md` with fix tasks, or
        **`exec`** to update checklist and implement fixes immediately (or, if
        no fixes remain, to confirm completion in chat).

    *(Model Rule: Halt for user response.)*

### Independent Acceptance Gate (active task only)

After the diff-review resolution gate establishes no outstanding
material changes, delegate one fresh general-purpose Goldfish Acceptance
Reviewer using [acceptance contract](../../../resources/output_contracts/acceptance.md).
Assign `execution/<round>/acceptance.md` at a new path. Supply the approved
checklist/work item, relevant requirements, baseline, current task scope,
verification commands authorized by the task and original review disposition.
Bind the reviewed source snapshot (including dirty files in task scope). Require
that the acceptance evidence refers to that same snapshot; if source has changed,
invalidate the affected evidence. In Continuous mode stop on unexpected changes;
authorized corrections use its bounded re-review route. Manual mode returns to review. 
If an acceptance result is incomplete, do not infer success.
Do not forward Builder conclusions as evidence. This contextual role is not a
new persona. It may execute authorized verification, not edit source or tests.

The assigned worker must perform acceptance, not a standalone comparative
source review or another diff review. Require actual independent execution of
applicable authorized verification and a verdict under the acceptance contract.
Do not count a source-review LGTM, skipped checks or Builder-reported results
as independent runtime evidence. If no runtime checks apply, record the
reason and independently verify the applicable non-runtime obligations.

Consume the artifact once. If failed, incomplete, or stale, report the blocker
and do not mark the work item complete. Manual mode uses the existing
checklist/exec resolution commands; Continuous may correct a concrete in-scope
failure only within its shared correction budget. An incomplete or stale report
is not acceptance. Changes invalidate affected review and
acceptance evidence; re-review the current scope before acceptance. Only when
accepted, record phase progress and concise observed outcomes in the approved
work item (if supplied and the phase authorization includes progress updates),
    preserving unresolved obligations and project
conventions. This is the sole authorized project-document update at completion;
no additional scope or specification changes. Return BLUF, report link and
work-item path; halt.
