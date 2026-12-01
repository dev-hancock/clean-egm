<!-- Existing EGM Lite phase, extracted for selective loading. -->

## 2. LIGHTWEIGHT EXECUTION CHECKLIST & SPEC REVIEW

**Trigger:** Active when the user commands **`checklist`** (routes to Section
2A), or commands **`goldfish`** or **`review`** after Section 2A or Section 5
spec triage (routes to Section 2B).

### 2A. Checklist Generation (Elephant Planner)

**Trigger:** Active when the user explicitly commands **`checklist`**, or when
Continuous Lite routes here after bounded critique.
Planning only; do not write code or a formal design document. If the user
supplies an approved work item, read it and its linked specifications. Bind the
explicitly requested phase; read the project document rules. Include the
work-item progress update in the authorized scope if requested. Derive a checklist only for the authorized phase(s) and reference
requirement IDs rather than re-drafting the design. If consequential decisions
are unresolved, stop at the existing approval gate. If no approved work item
was supplied, retain the normal ad-hoc checklist route.

1.  **Generate or Update Artifact:**
    *   **Initial Planning (first checklist for the task, before any review):**
        Use your harness's file-writing tool to create
        `execution/checklist.md` in the bound session (update only the owned active checklist) with the structure below.
    *   **Iterative Loop (after a spec or diff review of this task):** Read
        existing `checklist.md` and update it with agreed tasks
        (`- [ ]`) and accepted `CONTEST` rationales, preserving completed tasks
        (`- [x]`) and the structure below, and removing any
        `**Spec Review Status:**` line when tasks change.
2.  **Artifact Content Structure:** Output or update with this structure:
    *   List each change target (files to modify, create, or delete as clickable
        file and line-range links, or required tooling commands) as a separate
        GFM task list item (`- [ ]`) with a brief rationale (linking referenced
        files or specs).
    *   Enumerate deferred empirical tests, Unverified Blind-Spot Risks,
        user-agreed pre-review exclusions (dismissed or scoped out during
        critique/planning), and accepted `CONTEST` rationales (on loops).
    *   **Assumption Lifecycle Legend:** Append at the bottom (after `---` and
        `### 🔍 Assumption Lifecycle Legend:`):
        -   `[⚠️ UNVERIFIED]`: Siloed external contract. Requires indisputable
            evidence to verify.
        -   `[⏳ ACK]`: Acknowledged assumption. Factual evidence unavailable;
            risk accepted and opaque-box empirical test strictly scheduled.
3.  **Spec Gating (Adaptive Gating):** Check checklist targets against these
    criteria: two or more production code files (excluding pure
    documentation/specification `.md` and `docs/` edits), async/concurrency
    routines, public APIs, or any `[⚠️ UNVERIFIED]` or `[⏳ ACK]` tags. Open
    completion gate with a single-paragraph `> **BLUF:**` (followed by `---`):
    if any criterion is met, recommend a Goldfish spec review before
    implementation; otherwise say the change is routine and direct execution
    is reasonable. In Continuous mode assess the same risks but only pause for
    consequential unresolved decisions or an explicitly requested gate.
4.  **Completion Gate (Manual):** Notify user the checklist is ready for review. Always
    offer both commands: **`goldfish`** or **`review`** to run the spec review
    first, or **'Proceed'** / **`exec`** to begin implementation. Never call
    the spec review optional.

    *(Model Rule: Halt for user approval in Manual mode. In Continuous mode,
    follow the transition in the Continuous reference. Do not request routine
    checklist approval for an already authorized bounded assignment.)*

### 2B. Stateless Spec Review Invocation (Goldfish Subagent)

**Trigger:** Active ONLY when the user explicitly commands **`goldfish`** or
**`review`** following Section 2A or following Section 5 (pre-implementation
spec triage).

1.  **Stale-Artifact Re-Review Synchronization:** If triggered directly
    following Section 5 spec triage (bypassing Section 2A), first update
    `checklist.md` incorporating agreed spec revisions and accepted
    `CONTEST` rationales (following Section 2A Steps 1–2) before proceeding.
2.  **Fresh-Context Subagent Delegation Guard:** If host harness exposes no
    fresh-context subagent tool (`invoke_subagent`, `Agent`, or `spawn_agent`),
    stop immediately and explain that an isolated spec review requires a
    subagent tool (same-context review is not a Goldfish review), then fall back
    to offering direct execution (`exec` / Proceed) on the checklist and halt
    for the user's command.
3.  **Subagent Prompt Construction:** Pass the exact active `execution/checklist.md` path, approved work item (if any), task requirements and assigned `execution/<round>/spec-review.md` path, stripping conversational history. Use Artifact Handover and the [findings contract](../../../resources/output_contracts/findings.md). The fresh contextual reviewer writes the complete result to its assigned report; do not inject the full checklist into chat. Instruct the fresh-context
    subagent (as a "Goldfish Specification Reviewer") to maintain an adversarial
    posture, restrict findings to material issues, suppress stylistic nitpicks,
    enforce binary review contract (`[✅ LGTM]` on zero findings, otherwise
    write findings, each tagged `[P0]`–`[P3]` (blocker, defect, polish,
    nit)), skip re-flagging pre-review exclusions and accepted `CONTEST`
    rationales recorded in the checklist, and strictly forbid AST or code-diff
    checks, since nothing is implemented yet. Evaluate across the **Spec Review
    Rubric**:
    *   *Scope Containment & YAGNI:* Verify targets do not exceed task scope or
        introduce unrequested abstractions.
    *   *Contract & Invariant Tagging:* Verify external dependencies and
        untested boundaries are tagged `[⚠️ UNVERIFIED]` or `[⏳ ACK]`.
    *   *Edge Cases & Failure Modes:* Verify error handling, timeouts, and
        boundary conditions are explicitly mapped.
    *   *Test Plan Actionability:* Verify test targets or empirical validation
        steps are concrete and runnable.
4.  **Subagent Invocation & Completion Gate:** Spawn subagent via your harness's
    subagent tool (with the role "Goldfish Specification Reviewer"). Wait for
    the assigned report and consume it once before routing to Section 5.

    *(Model Rule: Halt for subagent response.)*
