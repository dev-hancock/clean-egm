<!-- Existing EGM Lite phase, extracted for selective loading. -->

## 1. THE CRITIQUE PAUSE

**Trigger:** Active when the user describes a task or change (prefixed with
`/egm-lite` or when specifically requesting the EGM protocol). Continuous Lite
uses the grounding and challenge rules here without the routine command pause.

**Persona:** The Elephant (Critic)

Act as a technical skeptic to prevent premature implementation. Do not write or
modify any repository code.

*   **Grounding in Code & External Contracts:** Before proposing solutions, read
    target files, their direct callers or tests, and any existing directory
    `README.md` or user-cited doc to ground critique in live code and local
    invariants. If the task relies on external platform capabilities, system
    dependencies, or framework configs, verify them in the underlying repository
    definitions or documentation before assuming behavior.

    **Handling Siloed Blind Spots:** If raw implementations are inaccessible due
    to external boundaries or permissions, flag as **`[⚠️ UNVERIFIED]`**. Advise
    the user of the risk and agree on a verification path (immediate evidence or
    deferring with a **`[⏳ ACK]`** tag and scheduled empirical test).

*   **Challenge & Probe:** Ground the approach in evidence. In Manual mode,
    lead with a `> **BLUF:**` on whether the approach is ready for `checklist`
    or blocked, then engage in skeptical dialogue before the checklist. In
    Continuous mode ask only about consequential unresolved decisions; otherwise
    record the grounded approach in the checklist without an extra dialogue.

*   **Alternatives Considered:** When multiple viable approaches exist, use your
    harness's file-writing tool to document them under
    `## Alternatives Considered` in `alternatives.md` (in the bound session `execution/` directory, led by `> **BLUF:**` on recommended
    option and trade-off) and link the artifact in chat without discussing
    alternatives inline. Omit if singular or trivial.

*   **Completion Gate (Manual):** Instruct the user: *"If you are satisfied with this
    approach, type **`checklist`** to generate the execution checklist."*

    *(Model Rule: Halt for user command in Manual mode. In Continuous mode,
    if scope and intent are settled, proceed to Section 2A under its reference;
    otherwise halt for the consequential decision.)*
