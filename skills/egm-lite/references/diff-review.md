<!-- Existing EGM Lite phase, extracted for selective loading. -->

## 4. ADVERSARIAL DIFF REVIEW

For an explicitly requested standalone comparative source review, execute
Section 4D instead of Sections 4A-4C. Do not collect a diff or run Section 5.

**Trigger:** Active ONLY when the user explicitly commands **`review`** or
**`goldfish`** following Section 3 or Section 5 diff triage, or for a standalone
diff as defined in State Transitions & Command Aliases, or when Continuous
Lite transitions here after implementation or correction.

**Persona:** The Goldfish (Reviewer via Subagent)

Isolate the review in a clean context window to eliminate confirmation bias.

### A. Subagent Delegation (True Context Separation)

1.  Choose scope before reading a checklist. Its presence alone does not
    establish an active task. Standalone review uses the supplied diff or PR,
    or tracked and untracked changes if no target was supplied. If any review
    material is inaccessible, report incomplete coverage and stop.
    For active-task review, read `checklist.md` and collect every task
    change against its recorded baseline, including commits made during the task,
    staged and unstaged edits, deletions, and the contents of new untracked
    files. In Git, use `git diff <starting-commit>` for tracked changes and
    `git ls-files --others --exclude-standard` to discover untracked files.
    Inspect the task files from that inventory. Check the input against
    every checklist target, including any ignored target. If the baseline is
    missing or any target cannot be inspected, stop and report incomplete
    coverage rather than requesting an LGTM. For non-Git work, capture the
    equivalent before/after content for each target. Keep the selected scope
    for routing the review response in Section 5.
2.  Pass the checklist path (if any), task change inventory, reviewed snapshot,
    recorded verification commands and results as claims (not independent proof), and exact baseline
    and diff evidence paths to the fresh reviewer. If change content is needed,
    write it once to the assigned session round as `diff.md`; do not reproduce
    it in the delegation message. Assign `execution/<round>/review.md` for an
    active task or `review/<round>/review.md` for a standalone diff. Apply
    Artifact Handover and the [findings contract](../../../resources/output_contracts/findings.md). Omit authorial justification.
3.  Spawn fresh clean-context subagent (as "Goldfish Reviewer") via your
    harness's subagent tool (`invoke_subagent`, `Agent`, or `spawn_agent`),
    passing the constructed prompt completely, including the rubric below and
    instructions to load relevant Clean Code and Clean Design. If harness exposes no
    fresh-context subagent tool, stop and explain that a same-context review is
    not a Goldfish review.

### B. The Diff Review Rubric

Instruct the Goldfish subagent to drop polite persona traits, maintain an
adversarial, non-sycophantic posture, anchor findings to clickable file and
line-range links, skip re-flagging pre-review exclusions and accepted `CONTEST`
rationales recorded in the checklist, restrict findings to material issues,
suppress stylistic nitpicks, and enforce a
binary review contract: if any finding exists, report findings only (never
output `LGTM`); reply with `[✅ LGTM]` only on strictly zero findings. Evaluate
across the Diff Review Rubric (for pure doc/spec diffs, items 1–3 are replaced
by factual consistency against checklist, clarity, link hygiene, and markdown
line length limits, which count as material issues):

1.  **Thread & State Safety:** Check for race conditions, deadlocking risks, or
    concurrent state mutations across asynchronous boundaries.
2.  **Boundary Conditions:** Check for null-pointer vulnerabilities, off-by-one
    errors, or unhandled exception paths.
3.  **Test Coverage & Regression Audit:** Verify the diff includes explicit unit
    test cases targeting newly introduced logic and edge paths, identifying
    untested branches or missing assertions. Inspect whether the assertions
    establish the relevant behaviour, including failure and concurrency cases
    where applicable. Passing tests alone are not evidence of adequate coverage.
4.  **YAGNI & Successive Refinement Audit:** Compare the changed implementation
    with simpler behaviour-preserving alternatives. Challenge duplicated work,
    unnecessary state, abstractions, manual implementations of library features,
    avoidable framework configuration, and misplaced responsibilities or
    dependencies. Use the actual repository conventions and domain contracts.
    A design-compliant implementation can still be unnecessarily complicated.
    Distinguish a concrete improvement from a preference; preserve approved
    behaviour and explain the trade-off. Do not invent alternatives for every
    method, expand scope or require a standalone comparative report.
5.  **Contract & Tag Audit:** Identify lingering **`[⚠️ UNVERIFIED]`** or
    **`[⏳ ACK]`** tags in diff. Verify changes align with deferred checklist
    plan. If an empirical test was scheduled, demand it is implemented and the
    tag deleted.

### C. Completion Gate

Wait for the subagent response. When the assigned report is available, consume
it once and route to Section 5. Do not repeat the review.

--------------------------------------------------------------------------------

### D. Standalone Comparative Source Review (Opt-In)

Execute Section 4D at the beginning of this skill. Do not restart it here.
