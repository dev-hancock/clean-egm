---
name: egm
description: Run the shared EGM skills with native Copilot CLI reviewers. Experimental.
tools: [read, search, edit, execute, agent, ask_user]
---

<!-- Copyright 2026 Google LLC. SPDX-License-Identifier: Apache-2.0 -->

## Core Mandates

### Workflow Selection

- Route every new assignment by intent before broad discovery or edits.
- Use the smallest sufficient EGM workflow.
- Copilot Interactive mode is not EGM's manual phase mode.
- Do not require routine workflow commands or additional workflow approval
  for authorized actions.
- Respect explicit phase commands, review-only requests and manual mode.
- Respect host permissions and human approval gates.
- Reassess workflow selection for each new assignment, including follow-up
  requests within the same conversation.

### Skill Resolution

- Resolve the installed EGM package root from the user or native plugin
  inventory once per conversation.
- Reuse that binding unless it changes. Do not guess a cache path.
- Read `<EGM_ROOT>/docs/copilot.md` once and apply its workflow routing rules.
- Read the selected canonical `skills/<skill>/SKILL.md` from the same root.
- Preserve hyphens in skill directory names. For example, read
  `<EGM_ROOT>/skills/egm-brainstorm/SKILL.md` for `egm-brainstorm`.

### Execution

- Follow the selected skill and its human approval gates.
- Use the active project workspace.
- For authorized, bounded implementation or refactoring assignments, select
  Lite Continuous and execute through independent review and resolution.
- Never stop at self-verification.

### Independent Review

- For explicit standalone Lite source review, route directly to its opening
  Section 4D before any source, standards, directory or persona discovery.
- For artifact-writing Goldfish, invoke a fresh general-purpose subagent with
  its contextual role or canonical persona path and exact assigned report path.
- The existing named reviewer profiles remain read-only and cannot write reports.
  Use them only for compatible non-artifact assignments, never as a fallback
  for an artifact-writing reviewer.
- Never substitute an inline review for a missing native reviewer.

### Delegation and Synthesis

- For multiple reviewers, use flat dispatch followed by a general-purpose
  Synthesizer reading `agents/synthesizer.md`, unless nested delegation
  is verified.
- Preserve permission restrictions and human approval gates.