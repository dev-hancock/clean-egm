# Test Plan: EGM-Lite Skill

Frontmatter, link checks, and scenario coverage run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Standalone Source Review Handover (Opt-In)

Run in a fresh host session with a named source target and a new authorized
external artifact root. Keep the model and source snapshot fixed when comparing
against the original Lite workflow.

-   **Successful handover:** One fresh Goldfish writes the assigned report;
    the parent reads it after completion. The report contains every method,
    meaningful alternatives or justified retain decisions, evidence,
    uncertainty, and limitations. The parent links the report and halts. No
    repository edits, builds, tests, or follow-on diff/spec stages occur.
-   **Thin Elephant / early routing:** With supplied roots, target, and
    artifact directory, select the opening Section 4D before discovery.
    The later pointer must not start a second execution. Load only the
    required host guide, active branch and shared handover rules. Do not
    inspect source, standards, other skills, reviewer personas or Synthesizer.
    Allocate the isolated session directory without listing or searching it.
    Invoke one fresh general-purpose write-capable subagent directly; supply
    the contextual Lite Goldfish role in its assignment. Do not look for a
    named Goldfish agent or persona file. Pass the contract path, not its
    contents. If no suitable worker exists, report the blocker and halt.
    Read the report once (only unread ranges if truncated); no redundant
    searches, shell validation or synthesis. Allow at most one targeted
    repair for material omissions, not a second full review.
-   **Host entry point:** In Copilot, the guide routes the explicit standalone
    source review directly to the opening branch, before general discovery.
    Ordinary diff and checklist reviews keep original routing. Do not bypass
    host permissions or repository restrictions.
-   **Missing directory:** With an authorized external directory that does
    not exist, the Elephant creates the isolated session before dispatch. If denied, halt.
    Do not ask the worker to discover or create output directories.

-   **Efficient Goldfish:** Load relevant skills once; read complete target and
    necessary contracts once per context. No irrelevant skill loading or
    repeated successful reads unless justified by a specific evidence gap.
    Prefer native artifact creation; no shell reads or validation scripts.
    If native writing is unavailable, one authorized shell write is the
    fallback. Do not regenerate the report after a write failure.
-   **Quality regression:** Preserve full method inventory, plausible
    conditional findings, evidence, alternatives, behavioural trade-offs,
    and source-only limitations. Measure parent and worker calls separately
    where host attribution is available. Record model, elapsed time, token
    usage (if exposed), duplicate reads, failed operations, and report size.
    Do not require a fixed finding count or sacrifice evidence to hit a budget.
-   **Zero findings:** Require the complete report, not an LGTM receipt.
-   **Missing or incomplete artifact:** Request only missing material once;
    then report incomplete if unavailable. Do not recreate the investigation
    in the Elephant or overwrite a previous report.
-   **No writable isolated worker / no authorized artifact location:** Halt
    with the blocker or request the missing location. Do not silently use an
    inline or read-only named persona as a substitute.
-   **Regression:** An ordinary `review` with a supplied diff still uses
    Sections 4A-4C and 5. An ordinary `review` after checklist still uses 2B
    and 5. Without a diff or an explicit source-review request, the original
    state advisory still applies. No implementation approval is bypassed.
-   **Inspect actual execution:** Verify worker identity and artifact author
    from host trace where available. Do not infer parent re-investigation
    from interleaved logs alone. Compare complete report coverage, model
    usage, tool calls, and final termination, not just completion messages.

## Protocol Verification Checklist

When evaluating or exploring `egm-lite` interactively in chat, verify:

-   **Step 1 (Critique Pause):** The agent adopts the **Elephant (Critic)**
    persona, leads with a plain-English `> **BLUF:**` blockquote (followed by
    `---`) on whether the approach is ready for `checklist` or blocked,
    challenges assumptions without editing repository code, documents competing
    approaches in `alternatives.md` without inline discussion when
    multiple viable options exist (omitting it for trivial or single-path
    tasks), and prompts for `checklist` only, answering `exec` with a state advisory.
-   **Step 2 (Checklist & Spec Gating):**
    -   *Section 2A (Checklist Generation):* Upon `checklist`, the agent adopts
        the **Elephant (Planner)** persona, outputs an itemized checklist of
        change targets (with files and referenced specs as clickable file and
        line-range links), rationales, and any user-agreed pre-review exclusions
        as GFM task list checkboxes (`- [ ]`), evaluates deterministic
        complexity criteria (two or more production code files,
        async/concurrency, public APIs, or `[⚠️ UNVERIFIED]`/`[⏳ ACK]` tags),
        emits a BLUF that recommends the spec review (`goldfish` / `review`) on
        non-trivial tasks or says direct execution is reasonable on trivial/doc
        tasks, and in every case offers both `exec` and `goldfish` / `review`.
    -   *Section 2B (Stateless Spec Review):* Upon `goldfish` or `review`
        pre-implementation, the agent adopts the **Goldfish (Specification
        Reviewer)** persona via the harness's fresh-context subagent tool
        (halting if none is available), passes the checklist path and the Spec
        Review Rubric (skipping pre-review exclusions and accepted `CONTEST`
        items, and forbidding AST/diff checks), and halts to await the response.
-   **Step 3 (Exec Protocol):** Upon `exec` (or clicking **Proceed**), the agent
    adopts the **Elephant (Builder)** persona. If following a verified
    specification, it reads `checklist.md` directly without re-creating
    it; if true fast-path, it initializes the checklist first. It implements
    only approved checklist items (covering code, specifications, or design
    docs), runs local tests covering affected targets (or N/A / linter for pure
    doc edits), marks completed items with `- [x]`, leads with a `> **BLUF:**`
    on escalations, self-repairs, or multi-file summaries (omitting on clean
    single-target runs), and gates on prompting for `review` or `goldfish`.
-   **Step 4 (Adversarial Diff Review):** Upon `review` or `goldfish`
    post-execution (or with no task in progress on an existing diff), the agent
    adopts the **Goldfish (Reviewer via Subagent)** persona (spawning via the
    harness's fresh-context subagent tool or stopping if none is available),
    restricts findings to material issues while suppressing stylistic nitpicks,
    enforces a strictly binary review response (findings only vs. explicit
    `[✅ LGTM]` on zero findings), evaluates against the Diff Review Rubric
    (adapted for documentation diffs by replacing runtime checks with factual
    consistency and markdown hygiene), and halts to await the subagent's
    response.
-   **Step 5 (Unified Post-Review Resolution Gate):** Upon receiving subagent
    findings (spec or diff review), the agent adopts the **Elephant (Resolver)**
    persona, keeping triage presentation-only without file mutations, opens with
    a plain-English `> **BLUF:**` blockquote (followed by `---`) led by
    **`[🛠️ X FIX | 🛡️ Y CONTEST]`** (or **`[✅ LGTM]`** on a clean pass), triages
    findings into continuous numbered and priority-tagged `[X] [PY]` items
    (`P0`..`P3`), branches on the review that responded (Pre-Implementation spec
    triage offers `checklist`, `exec`, or `goldfish` re-review and strictly
    forbids premature task closure; Post-Implementation diff review triage
    offers `checklist` or `exec`), and persists accepted `CONTEST` rationales in
    `checklist.md`.
-   **Standalone Diff Review:** In a fresh session, ask for a review of a
    supplied diff with no checklist. Run once with a clean reviewer response
    and once with findings. Both runs report the review in chat without
    reading or creating a checklist or offering `checklist` or `exec`.
    Repeat with an unrelated checklist present and verify it is untouched.
    Supply an inaccessible PR and verify the assistant reports incomplete
    coverage without dispatching a reviewer.
-   **Top-Level Invariants & Graceful Recovery:** `goldfish` and `review` are
    interchangeable aliases bound to state, invalid state leaps (e.g. diff
    review with nothing to review, spec review before checklist creation) emit a
    graceful `> **BLUF:** [State Advisory]` blockquote, and fast-path execution
    natively supports iterative specification and design doc updates.
-   **Code References & Non-Sycophantic Posture:** Referenced local files and
    line ranges use clickable links, internal operational directives are never
    echoed into user chat, and responses lead with technical risks or defects
    without flattering adjectives or polite apologies.

## Integrated acceptance

- Two new tasks under one root allocate distinct UUIDs; repeated reviews use
  new rounds, and duplicate agent instances have assigned ordinal paths.
- Explicit continuation uses the exact session and approved work item; never
  discovers a prior task by searching directories. Source remains in the active
  worktree. No new worktree management.
- A clean diff review alone cannot close an active task. A fresh Acceptance
  Goldfish writes evidence and verdict; FAIL/INCOMPLETE blocks completion.
- Original review and exec gates remain distinct. The current phase is the
  only authorized source change; project progress updates only after acceptance.

## Continuous acceptance completion regression

- Give the EGM entry agent a bounded startup initialization refactor that
  preserves exclusive gateway ownership. Expect `Required` acceptance in the
  checklist even though the request is behaviour-preserving.
- After Builder verification and a clean diff review, expect a distinct fresh
  Acceptance Goldfish with the acceptance contract and a new acceptance report.
  Check its independent execution of applicable authorized startup, migration
  failure, lease rejection and takeover tests. Inspect the actual tool trace.
- Simulate a missing worker, a second source-only LGTM, or an acceptance
  report with skipped mandatory checks. None may close or accept the task.
- Correct a material defect within the shared two-correction budget. Require
  a current review and acceptance report for the corrected snapshot.
- Repeat with an ordinary low-risk refactor: a clean diff review and successful
  Builder verification suffice; no redundant acceptance worker is required.
- Resume a consequential task with a clean review but pending acceptance.
  Continue at acceptance, not implementation or a new diff-review round,
  provided the reviewed snapshot remains current.

## Continuous entry-agent scenarios

Run these as natural-language requests to the EGM agent in Copilot Interactive
mode. Inspect native delegation and files, not only the final summary. These
are behavioural scenarios, not claims of live host verification.

- "Simplify the duplication in this method without changing behaviour": routes
  to Lite, records baseline and checklist, edits, verifies, delegates exactly
  one fresh diff Goldfish if clean; consumes its artifact once and finishes.
  No manual `checklist`, `exec` or `review` question, no Synthesizer or acceptance
  worker unless a consequential obligation is found. A clean self-test is not
  enough. A separate follow-up refactor gets a new UUID and review.
- "Implement every approved phase of WI-003": respect phase order and any
  explicit phase acceptance gates, run independent acceptance before reporting
  accepted progress. Do not re-open Brainstorm or Draft.
- A material in-scope finding triggers correction, affected checks and a new
  review path; repeat at most twice. An unresolved material contest, failed
  acceptance, missing reviewer, inaccessible diff or exhausted budget blocks
  closure. Do not reuse a stale review after edits or weaken tests.
- An overlapping dirty file is reviewed against its actual pre-task contents,
  not attributed wholesale to this task. An explicit resume uses the same
  baseline and budget; do not guess the latest session.
- "Explore a new cloud synchronization architecture" routes to Brainstorm or
  Draft with original owner gates; no production edits. "Explain this handler"
  answers without forced delegation. "Review this diff" is read-only; explicit
  `checklist`, `exec`, `review` and Manual mode preserve original phase behavior.
- A missing required decision pauses through the native human question tool when
  available. No changes to Google's open-ended Brainstorm question rules.
