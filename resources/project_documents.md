# Project Documents

## Core Mandates

- Preserve approved engineering intent. Specifications define required
  behaviour; work items define a particular change and its delivery plan.
- Use the active project's existing documentation conventions and indexes.
  Default to `docs/specifications/` and `docs/work-items/`. Do not invent a
  second design hierarchy, work tracker, or competing copy of requirements.
- Keep proposals, findings, and verification evidence in the session. Publish
  only approved intent. Review recommendations do not grant write approval.

## Specifications

Read the applicable existing specification before proposing changes. Extend it
in place when possible. Preserve existing requirement IDs, contracts, valid
content, and human-authored notes. Use the existing ID convention; when none
exists use stable, feature-local IDs. Check for collisions before publication.
Use the applicable parts of Google's [feature specification standard](document_standards/feature-spec-standard.md); link design alternatives and decisions in work items rather than duplicate them. Each requirement states observable behaviour, relevant invariants and acceptance
criteria (Given/When/Then where useful), with explicit scope and non-goals.
Do not prescribe implementation unless it is an approved constraint. Record
open questions separately; do not promote assumptions to requirements.

Use the configured `git config --get user.name` from the active project for a
new document's Author when available. Omit unknown author metadata; do not
invent a name, impersonate an approver, or ask solely to fill a header. Preserve
existing authors when updating documents. Use actual dates and a concise
provenance footer such as `Drafted with EGM (egm-brainstorm)`. Approval is the
explicit human decision, not the author field. Do not include session paths as
required project links. A new or ambiguous destination is a single owner
question at the existing publication gate. Re-read the destination before
writing; if concurrent changes conflict, stop and request a decision.

## Work Items

Use the existing Google [design template](../skills/egm-draft/references/design_doc.md)
as the work-item format. Retain the overview, goals, non-goals, open questions,
CUJs, technical plan, alternatives, detailed implementation and verification
plan. Add links and stable IDs for the affected specification requirements;
summarize those requirements rather than redefining them. Use relative Markdown
links resolved against the final document, not the temporary draft location.
Record explicit implementation phases only when needed, with scoped file changes,
acceptance obligations and runnable verification. No unresolved impactful
architecture decisions may be delegated to implementation. Preserve the existing
work-item naming/index convention; do not allocate an ID by guessing from an
unrelated directory. If no convention exists, use a descriptive kebab-case name.
Never overwrite another work item. An approved design IS the work item.

Publish only after the original draft section gates, independent review of the
current draft, resolution or explicit disposition of material findings, and
explicit publication approval. A draft may remain in the session for later review.
A design change affecting approved requirements must be agreed and reflected in
the specification; do not let a work item silently supersede the specification.

## Implementation and Progress

An explicit work-item phase authorization defines the execution boundary. Use
Lite's existing critique/checklist/exec/review/resolution stages. Continuous
Lite may connect routine transitions for all explicitly authorized phases; it
never bypasses the work-item acceptance or consequential owner gates. Reference the
approved work item and its specification, rather than copying another design.
A phase is not complete merely because files were edited or tests compiled.
Record the accepted phase, verification commands and observed outcomes in the
work item, with any deferred obligations or accepted risks. Keep raw logs and
independent review artifacts in the session. Mark completion only after the
required independent acceptance is established and findings are resolved or
explicitly dispositioned. Preserve unresolved obligations. No task-tracker
synchronization belongs to EGM.
