# Source-Tree Review (Opt-In)

Use only when the user explicitly requests a source-tree or codebase review.
Apply Session Artifacts and Artifact Handover from shared execution instructions.
The Elephant coordinates; do not independently investigate every source file.

1. Bind the requested root, scope, exclusions and review goal. Use a fresh
   general-purpose Goldfish for one bounded discovery pass: identify actual
   components, contracts, source/test roots and dependencies, and propose a
   non-overlapping scope partition. Write `scope.md` in a new review round.
   No source changes. Consume it once. If scope or permissions are ambiguous,
   ask the owner; do not silently exclude important parts.
2. Allocate bounded component assignments. Use relevant canonical lenses
   (design, codebase-details, structural, etc.) only where their questions add
   value. For actual source analysis, use the existing comparative-review
   contract and Clean Code/Design; tell each worker its bounded inventory and
   cross-boundary questions. Do not require every specialist to reread the
   entire repository. Preserve coverage gaps and allow following a dependency
   only to resolve a specific material question. Partition large scopes further
   rather than truncate them. Choose a small concurrent batch (at most five)
   and queue remaining assignments. Additional lenses must have distinct value.
3. Assign filenames by canonical persona plus scope or contextual review plus
   scope, and ordinals only for repeated instances. Each reviewer writes the
   complete report in its assigned path. No builds/tests unless separately
   authorized, no source or VCS edits. Use existing nested Synthesizer when
   supported or flat dispatch followed by compile-only synthesis. Do not
   expose sibling findings before independent work finishes.
4. Consolidate findings, evidence, disagreements, component coverage, omissions
   and incomplete reviewers into `egm-synthesizer.md` in the round. The
   Synthesizer reads report paths only. The Elephant consumes the consolidated
   artifact once, returns a BLUF and path, then halts. Do not claim whole-codebase
   coverage when any required partition was not reviewed.
