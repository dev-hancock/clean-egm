# Clean EGM: Sessions and project documents

This Copilot-targeted extension preserves the eight original EGM workflows, personas and approval
boundaries. It adds session-scoped artifact handovers, existing Synthesizer
compilation, and publication of approved project documents. No new agents,
workflow skills, hooks, manifests or task tracker. Other host adapters retain
their existing permission boundaries and may block artifact-writing routes.
Bootstrap retains its bounded structured scout/worker payloads; those are not
free-text reviewer reports.

## Configure

In the active project's instructions, optionally set `EGM artifact directory: .egm`.
Add `.egm/` to that project's `.gitignore` before use (the installer changes only
the EGM checkout). For a repository-read-only review configure an external root,
or explicitly authorize writing ignored `.egm/` files. A session UUID is generated
once; use the exact session path for continuation. Worktree cleanup may remove
local `.egm/`; choose an external root for persistent evidence. Native Copilot
worktrees isolate concurrent editing tasks; shared services and source outside
the worktree still need separate coordination.

## Use

Start an EGM workflow from the active project workspace. Provide the installed
package root only if the host cannot resolve it. Select the EGM agent and describe
what you want; explicit skill names are optional. Ordinary bounded modifying
requests route to Continuous Lite: critique, minimal checklist, implement,
verify, independent review and bounded resolution. Native Copilot Interactive
mode remains enabled. Use explicit manual phase commands for Google's original
pauses; review-only requests do not authorize fixes. No manually chosen run
directory is necessary.

- `egm-brainstorm`: explore, approve requirements, publish to `docs/specifications/`.
- `egm-draft`: use the exact specification and concepts brief, preserve the original
  section gates; write the internal draft. Review and resolve it; explicitly
  invoke Draft to publish the approved design into `docs/work-items/`.
- `egm-review` / `egm-review-loop` / `egm-resolve`: independent report artifacts,
  consolidation, original gates and explicit resolutions.
- `egm-lite`: bounded changes and approved work-item phases. Continuous is the
  entry-agent default; manual phases remain available. One fresh diff reviewer
  per completed assignment; at most two correction rounds. Separate independent
  acceptance is required for work-item progress and consequential behavioural,
  persistence, concurrency, security, external-contract or safety changes.
  A routine reviewed and verified refactor is not independent runtime acceptance.
- Explicit standalone file review: Lite 4D, one contextual Goldfish. Explicit
  source-tree review: Review's opt-in partitioned route, synthesis as needed.
- `egm-bootstrap` and `egm-drift-report`: preserve original documentation and
  drift behaviour; project documents are authoritative, internal artifacts excluded.

The project owns document names and IDs. Git user identity is used where available
for new author metadata; human approval is separate. Existing documents are not
migrated automatically. DevOps synchronization is intentionally external.

## Inspect a session

```text
.egm/sessions/<uuid>/
  brainstorm/concepts-brief.md
  brainstorm/01/egm-design.md
  brainstorm/01/egm-synthesizer.md
  draft/design-draft.md
  review/01/05-zoom-out/egm-zoom-out.md
  review/01/05-zoom-out/egm-synthesizer.md
  review/01/06-comprehension/egm-comprehension.md
  review/01/07-critic/01/egm-design-01.md
  review/01/07-critic/01/egm-design-02.md
  review/01/07-critic/01/egm-synthesizer.md
  execution/checklist.md
  execution/01/review.md
  execution/02/acceptance.md
```

Stages and rounds exist only when used. Artifacts are write-once per assignment;
the active brief/draft/checklist and resolution may be updated by their owner.
Parallel independent tasks get different UUIDs. Do not resume one session from
multiple Elephants at once. The instructions do not mechanically enforce write
permissions; actual native host behaviour needs testing.

## Acceptance exercise

Use a real feature in one Copilot worktree and a read-only source review in a
second. Verify unique UUIDs and output paths, no cross-session discovery or
writes, original approval pauses, publication only on approval, complete
individual reports and synthesis provenance, phase-scoped changes, independent
verification evidence and truthful completion. Test a denied artifact write,
a missing reviewer, and a failing acceptance result when encountered. Do not
run an expensive benchmark matrix just to validate every text change.
