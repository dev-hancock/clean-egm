# Comparative Source Review Contract

Use for an explicitly requested standalone source review in EGM Lite or an
assigned bounded source partition in EGM Review. The
Goldfish owns the investigation. This is a source review, not a specification,
implementation plan, or acceptance verdict. Write in plain English.

## Core Mandates

- Read applicable repository instructions, the complete target, and directly
  relevant standards once. Load `clean-code` and `clean-design` once via native
  skill discovery when available; otherwise read their entry files from the
  supplied package root if present. Read only references that resolve a real
  design or correctness question. Do not load unrelated skills (including
  graph/indexing tools) unless binding repository instructions require them.
- Follow direct callers, tests, or dependency contracts only to resolve a
  specific question. Use exact known paths and symbols. Search to resolve unknown locations
  or evidence, not to rediscover a file already read. Do not read
  workflow docs, other personas, task status, or unrelated source. Stop
  discovery once coverage is complete and material questions are answered or
  identified as unverified. Never trade away necessary evidence for speed.
- Read each file/range once in this context. If a read is truncated, continue
  from its actual boundary; never reread returned lines just for formatting,
  line numbering, or validation. Reopen only if a specific unresolved
  question requires evidence not available in context. Use native read/search
  tools; do not use shell scripts to duplicate them.
- Keep the report compact without dropping evidence, counterexamples,
  uncertainty, or alternatives. State each finding in full once, then cite its
  ID in method comparisons and conclusions. Summarize cross-method guarantees
  without restating every method. Simple methods need brief entries; use more
  detail where behaviour or design warrants it. Do not pad the report or
  invent alternatives to meet a length target.
- Use the assigned native writer to create the report once. A successful
  native write is sufficient; verify existence only if the write result is
  ambiguous. Do not reread the report or create validation scripts merely to
  count headings or methods. Check coverage while composing it. Return only
  status and path, or a blocker, as instructed by the assignment.

## Assignment and Scope

Record the actual contextual role or canonical agent identity, instance and
round if assigned. Record the absolute target path, assignment/report path, reviewed scope,
applicable standards, and whether evidence was inspected or executed. For a bounded partition list the files and coverage, then list
the complete inventory of methods or functions in scope (include private
helpers and overloads; identify overloads unambiguously). State any excluded
or unreadable material and why. Mark coverage complete or incomplete.

## Confirmed Defects

For each defect, provide a stable ID (`F-001`, etc.), severity
(Blocker | Major | Nit), affected file and lines, actual behaviour, violated
contract, evidence, consequence, and recommended correction. If none, say so.
Do not label an unverified dependency assumption as a confirmed defect.

## Potential Defects

Use the same fields, mark uncertainty explicitly, and state what evidence or
test would confirm or disprove the concern. A plausible failure mechanism
supported by source evidence is a potential defect even when it depends on
unverified external behaviour or no explicit contract violation has been
proven. State the triggering conditions, consequence, and unknown assumption.
Do not dismiss it merely because runtime evidence is unavailable. Do not
promote generic verification gaps or unsupported speculation to findings.
If none, say so. Finding IDs are unique across both sections.

## Method-by-Method Comparisons

Provide a separate entry for every method/function in the inventory. Compare
implementation alternatives, not merely the method against its callers.

### Method: <file, name and signature where needed>

- **Location and Responsibility:** Source lines and what the method owns.
- **Correctness:** Challenge existing behaviour before evaluating design.
  Check required results, errors, ordering, cancellation, concurrency,
  resource lifetime, and external effects where applicable. Trace plausible
  failure paths through callers and external dependencies. Link confirmed
  and potential findings by ID. Say which facts remain unverified.
- **Alternative:** For each non-trivial operation, consider a genuinely
  different implementation that might improve it (e.g. extracting a
  meaningful decision, simplifying control flow, or changing responsibility).
  Show sufficient code or pseudocode, including relevant helpers and call
  sites, when needed to judge a meaningful change in context. A precise
  description is sufficient when the trade-off is already clear. Do not
  present the existing implementation as its own alternative. If no useful
  alternative exists, explain why, regardless of method size. Do not invent
  an abstraction or manufacture a code sample to satisfy the format.
- **Comparison:** Explain what the alternative improves or worsens, and
  identify any changed guarantees. Compare the whole operation, not merely
  line count. Reject alternatives that hide important behaviour or introduce
  regressions. Do not assume existing behaviour is correct merely because it
  can be preserved.
- **Decision:** RETAIN | REFINE | CORRECT, with evidence. A retain decision
  may coexist with a potential defect requiring further investigation.

## Behavioural Guarantees

Record important invariants and failure paths across the reviewed methods.
Distinguish source-level reasoning from observed runtime behaviour. Do not
claim equivalence unless established by evidence.

## Verification Limitations

List relevant tests inspected, required but unverified behaviour, missing
sources, and what was not run. Report what would establish the remaining
claims. This source-only assignment does not execute builds or tests.

## Conclusion

State the outcome, coverage, and unresolved material concerns. The report
must be useful even with zero confirmed defects; LGTM alone is insufficient.

## Evidence Read

List each relevant file or standard actually consulted once (paths may be
relative to the stated repository or package root). Distinguish searches
from reads. Do not claim to have read a file or loaded a skill based solely
on a search result.
