# Evidence-driven verification and repair

Apply the normative CC rules and exceptions in [the skill](../SKILL.md), and applicable clean-design rules. Diagnostic evidence thresholds explain heuristic findings; they do not waive a directly observed standards violation. New/affected code must comply unless justified; historical debt is scoped separately.

## Source inspection

Start with the supplied paths and the question you need to answer. Inspect the relevant entry points, callers, contracts, configuration and tests. Expand only when evidence shows a relevant missing fact or affected boundary. Reuse unchanged context within the same assignment; do not repeat a full read, overlapping ranges or a failed path guess. Inspect current source before changing it.

### Optional graph-assisted discovery

If the repository already has a useful, current code graph, use focused relationship queries when they are faster than direct inspection. Check its version and freshness, and confirm material conclusions in current source. Do not require a graph, install one, refresh it for every task or dump a large report. Refreshing it needs write/command authority.

## Before running tools

1. Check the repository's actual toolchain, test runner and CI instructions. Use the repository’s established check commands. Choose the smallest checks that establish the relevant obligations.
2. Check working-tree state if authorised. Preserve existing changes. Inspect command effects and resource requirements. A read-only review does not authorise commands that write files or alter external state.
3. Do not install dependencies, modify configuration, use a live service or broaden the scope merely to run a check.

## Execution provenance and runner selection

1. **Identify the Snapshot:** Record the root, revision if available, relevant working-tree changes (including untracked inputs), configuration and dependencies. A revision alone does not identify a dirty tree. Use hashes or equivalent identity evidence when needed and permitted. Do not commit, stash or reset to establish a baseline.
2. **Build Before Testing:** For compiled checks, build the actual selected artifacts from that snapshot before execution, or prove that existing artifacts match the snapshot and configuration. A runner that builds and then tests is sufficient if both are evidenced. A timestamp, file existence, help command or later build is not proof. For interpreted checks identify the actual inputs and environment.
3. **Do Not Count Stale Results:** An execution against unknown or stale artifacts is unverified evidence. A later successful build cannot fix its provenance. A failed build does not permit testing old artifacts as current evidence. If inputs change, re-establish the affected snapshot and rerun invalidated checks if authorised.
4. **Use the Actual Runner:** Resolve the runner and supported selectors using known repository commands, supplied skills, manifests or CI. Use help/discovery only to answer a concrete missing syntax question. Use the diagnostic from a failed probe instead of trying speculative variants. If selection cannot be established, report the blocker rather than silently running everything.
5. **Run Meaningful Checks:** Batch compatible selectors when safe; preserve required isolation and order. Build once per unchanged configuration/snapshot unless a new build is required. Confirm the intended test identities, discovery/execution counts, results and skips. A non-zero count does not alone prove the right tests ran.

## Verification loop

1. Run the relevant authorised checks. Include required compilation, tests, type and analyser checks. None substitutes automatically for another.
2. Confirm actual execution; zero discovered tests is not a pass.
3. Investigate failures. Distinguish introduced defects, existing failures and environmental blockers.
4. If authorised to edit, fix introduced defects within scope. Do not weaken tests, skip checks or change dependency versions just to pass.
5. Rerun checks invalidated by edits. Broaden when actual affected shared components or integration risk warrants it. Reuse still-applicable results unless policy requires a fresh run.
6. Check the required guarantees and risks before completion. Report blocked or unperformed checks and missing evidence instead of claiming success.

## Reporting

Report exact executed commands in order, observed outcomes and selection/counts, actual snapshot and build/artifact identity, skipped checks and limits. Separate tool discovery, builds, attributable test runs and unknown-provenance runs. A build or a static review is not a test result. Tests cannot prove all architecture, timing or race guarantees merely by passing.

## Coverage verification

Use the existing collector, filters and approved targets. Run risk-relevant tests with permission; verify discovery, exit result, fresh non-empty coverage and source mapping. Preserve raw inputs. A generated report does not replace a failed test. Use method-level complexity and coverage evidence for [CRAP analysis](testing.md#crap-analysis) only when available. Consult [coverage risk gate](review-gates.md#coverage-risk-gate) for a specific hotspot or policy. Record the assessed population, meaningful branches, comparisons and limitations. Recollect when inputs change or policy requires it. Do not impose a universal percentage or block unrelated legacy debt.

## Review and approval

Map requirements and approved standards to evidence, not edited files. Use the relevant review rules rather than a mandatory full catalogue audit. Seek owner agreement for consequential deviations, changed contracts or migrations. Ordinary local choices stay within the active assignment. Disclose exceptions, baseline failures and missing evidence. Use the repository’s established verification commands; this reference does not grant execution permission.
