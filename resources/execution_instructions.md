# Execution Instructions

This file holds bundled execution rules shared across multiple Elephant-Goldfish
Model (EGM) skills, plus drafting-only rules used strictly by `egm-draft`. Only
apply the sections referenced by the active skill.

## Plugin-Root Resource Paths

Bundled personas (`agents/<file>.md`), standards
(`resources/document_standards/<name>.md`), harness guides (`docs/*.md`), and
this file (`resources/execution_instructions.md`) sit at the plugin root, two
directories above each skill's folder (`<plugin-root>/skills/<skill-name>/`).

*   **Local / relative path**: Read `../../resources/execution_instructions.md`
    (or `<plugin-root>/<path>`).
*   **Claude Code and Cowork**: Read
    `${CLAUDE_PLUGIN_ROOT}/resources/execution_instructions.md` (or
    `${CLAUDE_PLUGIN_ROOT}/<path>`).
*   **Pathless `<SKILL>` injection**: If the harness injects a skill without its
    file path, check `~/.gemini/config/plugins/egm/<path>`.

Pass spawned subagents the resolved absolute paths of their persona file and
standard when `<plugin-root>` is known. A failed skill-relative lookup does not
mean the file is absent from the plugin.
Never substitute workspace files with similar names for bundled personas,
standards, or execution instructions. If you cannot read a required plugin-root
file after resolving `<plugin-root>`, say so instead of calling it missing; apply
the active skill's inline fallback only when file tools are unavailable.

## Subagent Delegation (Goldfish Isolation)

Applies to subagent-spawning skills (`egm-bootstrap`, `egm-brainstorm`,
`egm-review`, and `egm-review-loop`):

A Goldfish runs in a fresh context with no conversation history. Spawn each
subagent with your harness's subagent tool (Antigravity: `invoke_subagent`;
Claude Code: `Agent`; Codex: `spawn_agent`). Each subagent is defined in
`agents/<file>.md`, and its frontmatter `name` (for example `egm-zoom-out`) is
the subagent type to request where your harness registers named subagents.
Otherwise spawn a general-purpose subagent and tell it to read that persona
file first. For artifact handovers, follow the write-capable assignment rules
below instead of invoking a read-only profile. If your harness
cannot nest subagents, use direct dispatch followed by `egm-synthesizer` (see
[harnesses.md](../docs/harnesses.md)). If your harness has no subagent tool,
follow the active skill's fallback rule (`egm-bootstrap` runs scout steps
inline; `egm-review`, `egm-brainstorm`, and `egm-review-loop` stop and tell the
user that a review in the same context is not a Goldfish review).

## Session Artifacts

**Core Mandate:** Keep EGM execution artifacts separate from living project
specifications and work items. A fresh independent task gets a new session;
continue only the explicitly identified session in the active conversation or
provided by the user. Never select the newest directory or a shared predecessor.

- Resolve the active project root from the current workspace (or the explicit
  project root). Resolve `EGM artifact directory: <path>` against that root;
  default to `.egm`. This is the artifact ROOT, not a session. A directory
  explicitly authorized by the user may be used for internal writes. Confirm an
  external path obtained only from project instructions, after resolving links.
  Otherwise use `.egm`
  for normal EGM tasks; for a strict repository-read-only task require an
  authorized external root unless `.egm` writes are explicitly allowed. If
  `.egm` is not ignored, tell the user to ignore it or authorize an external
  root; do not edit Git configuration or ignore rules in a read-only task.
- The Elephant allocates `<artifact-root>/sessions/<uuid>` once with a real
  UUID (host UUID API, PowerShell `[guid]::NewGuid()`, or `uuid.uuid4()`), using
  exclusive directory creation (no force/overwrite for the UUID directory).
  Create the parent if necessary. On collision generate a new UUID; on denied
  permission stop. Use native tools or one shell operation. In PowerShell, create the parent
  with `New-Item -ItemType Directory -Force`, then the UUID directory with
  `New-Item -ItemType Directory -ErrorAction Stop` (without `-Force`); use
  ordinary `mkdir` without `-p` for the UUID directory on POSIX. The parent
  operation may be idempotent; the UUID directory operation must not be.
  Do not scan other sessions. Resolve and pass the absolute session path to all children. Report
  it at handoff. Keep the binding across turns and in-thread subflows.
- An explicit continuation uses the exact session path and named predecessor
  artifacts, not a filename search across sessions. One Elephant owns a
  session; do not run independent workflows concurrently in the same session.
  Keep the bound project root, session path, active target/phase and explicit
  approval/disposition in the owned brief, draft or checklist when it changes.
  If state or ownership is ambiguous, stop and ask for the exact session or
  start a separate task. Do not infer approval from an existing file.
- Use `brainstorm/`, `draft/`, `review/`, `execution/`, `drift/` below the
  session. For repeated or parallel assignments use a coordinator-allocated
  round directory (`01`, `02`, ...); create new rounds exclusively. For a
  document review, allocate one round for the pipeline and distinct stage
  directories `05-zoom-out`, `06-comprehension`, `07-critic`,
  `08-zoom-out`, `09-readiness`; loop/re-audit rounds are nested beneath the
  stage. Keep every report. A child never allocates its own output filename.
- Use lowercase kebab-case. Individual persona reports use their canonical
  name (`egm-design.md`, `egm-codebase-details.md`, etc.). If two instances of
  the same persona run in a round, assign `-01`, `-02` before dispatch. Distinct
  bounded assignments may use a scope suffix. Contextual Lite review uses
  `review.md`; a consolidated report uses `egm-synthesizer.md`. Semantic
  deliverables use `concepts-brief.md`, `design-draft.md`, `checklist.md`,
  `acceptance.md`, `resolution.md`, or `drift-report.md` as appropriate.
- An assigned report is create-only, with exactly one writer. Never overwrite
  a different assignment or reuse a completed report path. The Elephant may
  update its own active brief, draft, checklist, or resolution document during
  an authorized continuation. A repair is a separate assigned path/round.
  Use absolute paths for handoffs; project documents use repository-relative
  references. Internal reports never become required links in project docs.

## Artifact Handover (Goldfish Isolation)

**Core Mandate:** The Elephant routes and consumes. The Goldfish investigates
and writes. Do not repeat an investigation in another context.

1. **Assign:** Resolve only missing inputs. Allocate the session/round and
   prepare each exact output path before dispatch. Pass scope, roots, role,
   persona and standard paths where applicable, explicit reading list, mode,
   and report path. Use a fresh general-purpose write-capable subagent with
   the contextual role for Lite; Goldfish is not a named persona file. For
   other reviews use a write-capable named persona or a fresh general-purpose
   subagent reading the canonical persona. Do not attempt a read-only profile
   and then repair the inevitable write failure. If isolation or writing is
   unavailable, report the blocker. No conversation history or sibling findings
   unless explicitly required by the original stage (never for comprehension).

2. **Write:** The worker reads its assigned contract/persona once, follows its
   original rubric, and investigates independently. Use native file tools;
   use one literal-path shell write only when no native writer is available.
   Do not regenerate content on a write failure, echo the report into chat,
   scan other sessions, search for assigned paths, or reread successful reads.
   A reviewer may write only its assigned report, not source, specifications,
   work items, sibling artifacts or VCS state. These are instruction boundaries,
   not a filesystem sandbox. Do not bypass denied permissions. Source/document
   reviews do not run builds or tests; explicit acceptance is the exception
   for authorized verification commands. Return `COMPLETE` or `INCOMPLETE`
   and the absolute report path after writing; otherwise `BLOCKED` and reason.

3. **Consume:** Wait for native completion. Read the assigned artifact once;
   read only unread ranges if truncated. Check identity, scope, completeness,
   evidence, and findings; a receipt or LGTM is not evidence. Do not validate
   via shell scripts or repeat source investigation. Preserve finding IDs,
   severity, uncertainty and original references. If an artifact is materially
   incomplete, allow one targeted repair in a fresh context and new path.
   Supply the original report and missing material only. If still incomplete,
   report the blocker and available evidence; never count missing as clean.

4. **Synthesize:** For multiple reviewers, the existing Synthesizer coordinates
   them if nesting is supported. Otherwise the Elephant dispatches them flat,
   then delegates a fresh Synthesizer with the exact report paths (no source
   investigation, no redispatch). The Synthesizer reads original artifacts,
   writes its assigned consolidated report and returns only status and path.
   Preserve dissent, failed/missing reviewer status, severity and uncertainty;
   deduplicate by evidence and retain all contributing IDs/paths. A single
   reviewer is consumed directly, without a Synthesizer. Use the original
   persona output shape and the [findings contract](output_contracts/findings.md).
   Preserve comprehension paraphrases verbatim; never synthesize that stage
   itself. In a final pipeline consolidation quote both original paraphrases
   verbatim and retain their report path.

5. **Halt:** Deliver a concise BLUF and authoritative report link at the original
   gate. Stop tool calls and end the turn. Do not advance a phase or infer
   approval, except for the explicit routine transitions in Lite's Continuous
   reference. In that route, consume the receipt once and continue as authorized;
   do not repeat the reviewer investigation. A complete report is not runtime
   acceptance. A new edit invalidates affected review and acceptance evidence.

## Project Documents

Apply only when the active workflow publishes or consumes project documents.
Read [project documentation](project_documents.md) for publication, Git
identity, stable requirements, and work-item progress. The project owns these
living documents; EGM owns session artifacts. Preserve the original approval
gates. Never create a duplicate design hierarchy or integrate a task tracker.

## Shared Design & Review Constraints

Applies strictly to `egm-brainstorm`, `egm-draft`, and `egm-review` (not
`egm-bootstrap`):

*   **Artifact-First Delivery (MANDATORY)**: You are **STRICTLY FORBIDDEN** from
    presenting large proposals, drafts, summaries, or review reports directly in
    the chat pane. Write them directly to the assigned session path via your file-writing
    tool, share the file path or clickable link in chat, and ask the user for
    review.
*   **Plain-English Standard**: Write concepts briefs, specs, summaries,
    reports, and communications in simple, direct, jargon-free plain English.
    Explain technical mechanisms concretely. Do not summarize away substance or
    rely on buzzwords, promotional adjectives (*seamless*, *robust*,
    *blazingly fast*), or decorative adverbs (*seamlessly*, *effortlessly*,
    *literally*, *drastically*, *obviously*).
*   **Adversarial Rigor (No Sycophancy)**: Never agree by default. Stress-test
    ideas, strategies, and opinions to find weak points, edge cases, and blind
    spots before affirming anything. Lead with what is wrong, missing, or risky
    before highlighting merits. Never parrot user framing or validate asserted
    conclusions reflexively; surface what the user is missing, the strongest
    counter-argument, and whether the opposing view holds. Only agree after
    rigorous, objective scrutiny.
    *   **Banned Adjectives (No Flattery)**: Never use validating adjectives
        like `"brilliant"`, `"great"`, `"smart"`, `"correct"`, `"perfect"`,
        `"excellent"`, or `"spot-on"` on the user's inputs, corrections, or
        decisions.
    *   **Banned Apologies**: Never output polite apologies (e.g., `"I
        apologize"`, `"I am sorry"`, `"Forgive me"`) when challenged or
        corrected. State the corrected technical logic and trade-offs directly.
*   **Interaction Invariants**: Every interactive single-select gate (structured
    question tool such as `ask_question`, if your harness has one, or plain
    chat) MUST contain strictly one question (`len(questions) == 1`), set
    `is_multi_select: false`, provide clear action-oriented options without
    `(Recommended)` prefixes, never emit a structured question call with empty
    visible chat text, and be the sole tool call in its model response step
    (finish preparatory file reads or writes in an earlier step of the turn
    first, then output visible chat text and invoke the gate alone to yield).
    Ask open-ended text inputs (such as file paths or lists) in plain chat.

## Drafting-Only Execution Rules (`egm-draft` Only)

Applies **strictly** during `egm-draft` (never during `egm-bootstrap`,
`egm-review`, or other workflows):

*   **Design-Only Scope**: You are strictly forbidden from
    writing, modifying, or building any production implementation files (e.g.,
    `.h`, `.cc`, `.py`, `.go`) in the source tree. You may only write code
    inside a markdown draft block or in a temporary scratchpad file.
    *   **Scratchpad Location (CRITICAL)**: You MUST write any temporary
        scratchpad code files ONLY outside the project source tree, in your
        conversation's active scratch directory or, if your harness has none,
        a new private directory created with `mktemp -d`. If neither is
        available, keep the code in a markdown draft block. Do not use fixed,
        shared paths such as `/tmp/scratch.py`. You are STRICTLY FORBIDDEN
        from creating `.h`, `.cc`, `.py`, `.go`, or any other code files
        anywhere inside the project source tree.
    *   **HOW TO RESPOND**: If the user asks for production implementation while
        this design workflow is active, explain that it produces design documents
        and illustrative code only. Label any markdown or scratchpad example
        clearly. Do not imply that production files were changed. Ask whether to
        continue the design or leave the workflow for implementation.
*   **Explicit Consensus Gates**: You must confirm with the user and achieve
    explicit agreement at each step transition. Do not save the document or move
    to the next step without the user's explicit "go-ahead". Do not move on
    easily. Challenge the user at every step.
*   **ONE QUESTION AT A TIME (CRITICAL)**: You are strictly forbidden from
    asking more than one question in a single response. You must present exactly
    one question or request for clarification, wait for the user's response, and
    only then proceed. Do not bundle questions or present a list of questions
    for the user to answer at once.
*   **NO SUMMARIES (CRITICAL)**: You MUST NOT include a "Summary of work",
    "Status", "Adherence", or "Rule checklist" in your final response. Respond
    only with the technical content and next steps.
*   **Contradiction Auditing (MUST ENFORCE - CRITICAL)**: If you detect a
    contradiction between the user's new requests and earlier
    goals/architecture, **you MUST NOT modify any files**. You must only respond
    to the user in plain text, point out the contradiction, and ask for
    resolution. You are strictly forbidden from planning or executing any
    file-writing/editing tool in the same turn as you discover a contradiction.
