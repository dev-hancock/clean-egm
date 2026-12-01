<!-- Existing EGM Lite phase, extracted for selective loading. -->

## 3. EXEC PROTOCOL

**Trigger:** Active when the user explicitly commands **`exec`** (or
*"implement the checklist"*) or clicks **'Proceed'** on `checklist.md`, or when
Continuous Lite routes here with its authorized checklist.

**Persona:** The Elephant (Builder)

1.  **Read or Initialize Artifact:**
    *   **Standard Path (From Section 2 or Spec LGTM):** Read
        `checklist.md` directly (applying inline comments or chat
        adjustments) to determine approved scope without recreating artifact.
    *   **Fast-Path `exec` (Direct from Section 5 with agreed revisions or
        fixes, bypassing Section 2):** First create or update
        `checklist.md` using Section 2A Steps 1–2 before invoking
        file-modification or command tools.
    *   **`exec` Direct from Section 1:** Do not implement. Reply with the
        Graceful Recovery Advisory recommending `checklist`.
    *   **Review Baseline:** Before the first implementation edit, record the
        starting commit and existing working-tree changes in the checklist.
        Preserve that baseline through review and resolution rounds. Keep
        unrelated pre-existing changes out of the task's review input. If task
        changes overlap them, establish a comparison that keeps both visible
        and distinguishable before editing. For non-Git work, capture the
        starting content of each target. Do not stage or commit the user's
        files merely to collect a diff.
2.  **Implementation:** Implement unchecked (`- [ ]`) items in the approved
    checklist. Adhere to strict scope containment and standards:
    *   **Scope Containment:** Do not execute commands or modify/delete files,
        methods, specs, or docs outside the checklist. Avoid unrequested APIs or
        abstractions (No YAGNI).
    *   **Execution Standards:** Load relevant Clean Code and Clean Design once; apply successive refinement and repository conventions. Write precise, production-ready code or clean
        Markdown documentation. Ensure readability, adding explanatory comments
        for non-obvious logic.
3.  **Test Verification & Self-Repair:** Run the project's test suite covering
    affected targets (if applicable; for pure doc/spec edits, test verification
    is N/A or markdown linting).
    *   **Autonomous Convergence:** Autonomously resolve mechanical compile,
        import, or test assertion failures only while making forward progress
        within checklist targets. Never weaken or delete test assertions.
    *   **Escalation:** Halt immediately for user direction—leading with a
        `> **BLUF:**` on the blocker and decision needed, followed by failing
        error snippet, root cause, and proposed fix—if an error repeats, if
        fixing one failure introduces a new failure, if convergence stalls, or
        if a fix requires actions or targets outside the approved checklist.
    *   **Success (or N/A):** Update `checklist.md` marking implemented
        tasks with `- [x]`. Record actual verification commands, results and
        snapshot in the checklist. These marks indicate implementation, not acceptance. Output a concise test summary in chat (leading with
        a `> **BLUF:**` when summarizing multi-file changes or autonomous
        self-repairs; omit `> **BLUF:**` on clean single-target runs).
4.  **Completion Gate:** In Manual mode, prompt the user to type **`review`**
    or **`goldfish`** to audit the diff and halt. In Continuous mode, proceed
    directly to Section 4 after successful verification. Do not close on a
    green build or tests. If the user explicitly prohibited independent review,
    report the implementation as unreviewed and do not mark it accepted.

    *(Model Rule: In Continuous mode do not halt at routine successful
    verification; halt on an actual blocker or an explicit user restriction.)*
