# Goldfish Findings Contract

Use the canonical persona's output format. Write its complete findings to the
assigned path, not the native result. Add the following provenance without
changing its lens or mode. For comprehension, retain both verbatim paraphrases
before findings; for brainstorming, retain alternatives and counterarguments.

- Author: canonical agent or contextual role; instance and round if assigned.
- Target, scope, mode, standards, and evidence read; exclusions and limitations.
- Stable local finding IDs, severity, location, evidence, reasoning, consequence,
  recommendation, and uncertainty/verification needed. Retain the active
  review rubric's severity scheme; do not invent a second classification. Explicitly state zero
  findings when appropriate. Incomplete scope is not zero findings.
- For potential defects state a plausible source-supported mechanism and unknown
  condition; do not require runtime proof to report a potential defect.
- Preserve the persona's required questions, paraphrases, risk dimensions,
  counterarguments, rejected alternatives and conclusions. Do not flatten them
  into a generic summary.

A consolidated report lists every requested instance and its status and original
path. Cite findings as `<relative-report-path>#<local-id>` to avoid collisions;
retain contributing IDs when merging duplicates. Preserve conflicting evidence,
severity and uncertainty. Do not silently downgrade or discard a finding. State
incomplete coverage separately. The Synthesizer reads only assigned reports; it
does not independently verify source or claim test execution.
