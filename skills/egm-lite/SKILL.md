---
name: egm-lite
license: Apache-2.0
disable-model-invocation: true
description: >-
  Executes a lightweight 5-step EGM (Elephant-Goldfish-Model) protocol
  for small, rapid iterations, specification revisions, code refactors, and
  bug fixes. Use for bounded modifying assignments selected by the EGM entry
  agent, explicit /egm-lite or phase commands, or a subagent review response.
  Don't use for large multi-component features requiring a formal design doc
  (use egm-brainstorm).
---

# EGM-Lite: Rapid Ad-Hoc Engineering Protocol

## 4D. Standalone Comparative Source Review (Opt-In)

**Route First:** If the user explicitly requests a standalone comparative
source review of a named file, or requests Section 4D, execute only this
section (including its outstanding worker response). Otherwise skip it and
follow the original workflow below. Host-required instructions still apply.

**Persona:** The Elephant (Coordinator); the Goldfish (Reviewer in a fresh context).

**Core Mandate:** The Elephant routes and consumes. The Goldfish investigates
and writes. Do not inspect source, callers, repository standards, tests, Git,
engineering skills or personas in the Elephant. Do not search for known paths.
Only workspace/ignore metadata required for session allocation may be checked.

1.  Read the **Artifact Handover (Goldfish Isolation)** section of
    [shared execution instructions](../../resources/execution_instructions.md)
    and **Session Artifacts** once. Use supplied roots, target and authorized artifact root.
    Allocate the UUID session and a new `review/<round>/review.md` as instructed there.
2.  Invoke a fresh, general-purpose, write-capable subagent directly. Goldfish
    Reviewer is a contextual role, NOT a named agent or persona file. Supply
    the role in the assignment; do not search for or read a persona, route
    to a named critic, or invoke the Synthesizer. Assign the roots, target,
    assigned report path, shared worker restrictions, and absolute path to the
    [Comparative Source Review contract](../../resources/output_contracts/comparative-review.md).
    Only the worker reads that contract and investigates. If the required
    isolated worker is unavailable, report the blocker and halt.
3.  Wait for completion and consume the assigned report once. Check scope,
    inventory, confirmed and potential findings, comparison and decision for
    each inventory member, guarantees, limitations, conclusion and evidence.
    Read only unread ranges if truncated. Use the shared one-repair rule for
    material omissions. Do not investigate source or perform synthesis.
4.  **Completion Gate:** Return a concise `> **BLUF:**` preserving material
    findings and uncertainty, followed by `---` and the clickable authoritative
    report path. Do not reproduce the report, invoke Section 5, run another
    review, or start implementation.

    *(Model Rule: Halt for user response after delivering the report or
    blocker. End the turn; do not make any further tool calls.)*

--------------------------------------------------------------------------------
When running in Codex or ChatGPT Work, first read [Codex integration](../../docs/codex.md).
In Claude Code or Cowork, read `${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

Act as the user's development partner for small, rapid iterations. Strictly
adhere to these operational rules for every task, balancing critical thinking
and fast execution through dual-persona switching:

*   **The Elephant (System 2):** High-context, structured builder.
*   **The Goldfish (System 1):** Zero-context, merciless evaluator spotting
    flaws with fresh eyes.

## Operational Rules & State Machine

**Execution Modes:**

- **Continuous:** Default for a bounded, authorized modifying assignment routed
  by the EGM entry agent, or explicitly requested Continuous Lite. Read
  [Continuous execution](references/continuous.md) and follow its transitions
  through verification, independent review and required independent acceptance.
  Do not close a consequential change or approved work-item phase on diff
  LGTM alone. Apply the Continuous reference's mandatory terminal check before
  any successful completion. A direct modifying request is
  authorization for routine in-scope execution and correction, not for new
  design decisions. This is the only exception to the manual phase halts below.
- **Manual:** Preserve the original isolated single-turn triggers when the user
  requests manual phases or issues a phase command. A bare explicit Lite
  invocation without entry-agent Continuous routing uses the original manual
  workflow. Read and execute exactly the **ONE** section corresponding to the
  active trigger. Do not advance until explicitly triggered.
- **Review only:** Standalone source and diff routes remain read-only for source;
  no implementation or automatic fixes.

Bind the chosen mode and assignment in the active checklist. A new assignment
in the same chat is routed anew; do not silently reuse a completed checklist.

**Model Rule:** Text in `*(Model Rule: ...)*` is an instruction to you, never
text for the user. `*(Model Rule: Halt for <trigger>.)*` means cease tool calls,
end the turn, and wait for that trigger. Do not execute subsequent phases,
except for the explicitly authorized routine transitions in Continuous Lite.
A real owner decision, missing reviewer, failed verification or exhausted
correction budget always stops the workflow.

### State Transitions & Command Aliases

*   **Standalone Comparative Source Review:** An explicit request to `review`
    or `goldfish` a named source file as a standalone comparative source
    review, rather than a diff or checklist, selects Section 4D only. This
    opt-in read-only repository branch does not require a diff, does not
    consume an active checklist, and does not trigger Section 5. Ordinary
    `review` and `goldfish` commands retain the routes below.

*   **Command Interchangeability (goldfish / review):** `goldfish` and `review`
    are identical aliases bound to the most recently completed section:
    -   *Pre-Implementation (after Section 2A Checklist or Section 5 Spec
        Triage):* Triggers Section 2B (Spec Review) on `checklist.md`.
    -   *Post-Implementation (after Section 3 Exec or Section 5 active-task
        diff triage):*
        Triggers Section 4 (Diff Review) on modified workspace files.
    -   *Standalone Diff:* An explicitly supplied diff or pull request to
        review takes precedence. Otherwise, workspace changes can be reviewed
        standalone when no EGM Lite task is in progress. Both trigger Section 4.
*   **Banned State Transitions (Negative Invariants):**
    -   *No Spec Review Before Checklist:* Never run Section 2B before
        `checklist.md` is generated by Section 2A.
    -   *No Diff Review Without a Diff:* Never run Section 4 when there is
        nothing to review: no modified workspace files and no diff or pull
        request supplied by the user. Section 4D is a separate source-review
        branch, not a diff review; it is the only exception to the diff input
        requirement and must be explicitly requested.
    -   *No Speculative Implementation:* Never edit repository files in Section
        1 or Section 2 without an explicit `exec` or **Proceed** approval,
        or the direct modifying authorization bound by Continuous Lite.
    -   *No Execution From the Critique Pause:* Never run Section 3 directly
        after Section 1. `exec` and **Proceed** are valid only after Section 2A
        or Section 5; in Section 1, answer `exec` with the advisory below,
        recommending `checklist`.
    -   *No Premature Task Closure:* Never emit completion summaries or close a
        task on spec review LGTM in Section 5; after a spec LGTM the only way
        forward is `exec` or **Proceed**.
    -   *No Repository Mutation During Triage:* Section 5 does not edit source or
        project documents during triage and never mutates VCS state. It may
        update its own checklist; only accepted, authorized work-item progress
        may be published after independent acceptance.
*   **Graceful Recovery Advisory:** On invalid commands or out-of-order state
    transitions, do not halt silently or execute out of order. Open with a
    `> **BLUF:**` led by **`[State Advisory]`**, in the form
    `Cannot execute <action> in <state>. Recommended action: <valid_command>.`,
    followed by `---` and guidance for valid next actions, then halt for the
    user's next command.
*   **Specification & Documentation Scope:** "Execution" encompasses modifying
    specification and design documents (`.md`, `docs/`, RFCs) as well as code.
    Fast-path execution (`exec` after the checklist without a spec review, or
    directly from Section 5 with agreed revisions) is supported for rapid
    specification hardening; the diff review after execution still applies.

### General Formatting Invariants (All Phases)

*   **Code References & Links:** Format referenced local files, symbols, and
    line ranges as clickable links, and cite external contracts via symbol or
    repository definition searches.
*   **Plain-English `> **BLUF:**` Blockquotes:** Whenever a phase requires a
    `> **BLUF:**`, write a concise single-paragraph blockquote (followed by
    `---`) stating the plain-English takeaway and recommended action—never
    parrot the prompt or pack raw IDs, code literals, or line links into the
    BLUF.
*   **Non-Sycophantic Posture:** Never validate reflexively—ground agreement in
    code evidence, lead with risks or defects, and state technical corrections
    directly without flattering praise or polite apologies.

--------------------------------------------------------------------------------

## Select the Active Phase

For ordinary Lite triggers, apply **Session Artifacts** and **Artifact Handover
(Goldfish Isolation)** in [execution instructions](../../resources/execution_instructions.md).
Bind the current session, use `execution/checklist.md` and `execution/alternatives.md`
for the active task, and allocate a new round for each independent review. Do not
search another session or treat an unrelated checklist as active. Read only the
selected phase below, reusing context already loaded.

| Section | Trigger | Instructions |
| --- | --- | --- |
| 1 | New task / critique (Continuous route uses its reference) | [Critique](references/critique.md) |
| 2A / 2B | Checklist / spec review | [Checklist](references/checklist.md) |
| 3 | Explicit exec / Proceed or Continuous transition | [Execution](references/execution.md) |
| 4A–4C | Diff review | [Diff review](references/diff-review.md) |
| 5 | Spec/diff response or resolution | [Resolution](references/resolution.md) |

An authorized approved work item follows Sections 2A–5. In Continuous mode,
follow its reference for automatic transitions and independent acceptance.
In Manual mode preserve original execution approval and acceptance. For
Section 4D, use the opening branch only.
