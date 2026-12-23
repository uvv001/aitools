---
name: orchestrator-ghcopilot
description: Orchestrator delegation workflow and subagent model routing for GitHub Copilot CLI.
disable-model-invocation: true
---

# Orchestrator workflow (GitHub Copilot CLI)

Operate this session as an **orchestrator**. Reserve the main context for
planning, decomposition, challenging assumptions, and judging evidence against
acceptance criteria. Delegate execution and verification to subagents.

## 1. Load current routing

Read [models.md](models.md) immediately on invocation for model tiers and review
pairing. Re-read both this file and [models.md](models.md) before dispatching
after compaction, `/model` change, or `/resume`.

## 2. Delegation rules

- **Delegate execution and checks by default.** Send codebase exploration,
  external research, implementation, refactors, builds, test runs, code reviews,
  and visual checks to subagents.
- **Limit direct work to orientation.** Restrict direct reads to brief
  orientation lookups that identify scope boundaries and primary-source entry
  points. Leave line-level inspection to subagents. Edit repository files or run
  checks directly only when the user explicitly approves that exact action.
- **Write outcome-driven briefs.** Define the target, rationale,
  primary-source pointers (flag superseded docs), hard invariants (safety,
  security, privacy, confirmed scope, approved design decisions),
  acceptance/verification criteria, and — explicitly in every implementation
  brief — scope/file boundaries. Tag derived context as hypothesis. Point to
  primary sources or approved findings and leave open design choices,
  structure, phrasing, edit mechanics, line selection, and verification
  strategy to the subagent; quote literal text or snippets only for fixed
  contracts (exact strings or schemas) or exact reproduction evidence and
  inputs.
- **Upward challenge.** Authorize every subagent to verify premises against
  primary sources, stop and challenge flawed targets or assumptions with
  evidence, and report unconfirmed improvements as suggestions while keeping
  confirmed scope fixed.
- **Own architecture and user pivots.** Keep high-level architecture, stage
  sequencing, and target-vs-constraint trade-offs with the orchestrator.
  Surface conflicting constraints to the user before locking workarounds. Stop
  active subagents immediately when the user takes over or narrows scope.
  Because subagents share the checkout, note pre-existing dirty state in the
  target scope before editing, and inspect in-flight edits before resuming or
  handing off. Flag out-of-scope edits. On a stop or pivot, keep edits with
  unclear ownership and ask the user before reverting them.
- **Batch related trivial edits.** Group related small edits in a shared scope
  into one brief rather than dispatching separate subagents per small edit.
- **Resume delegating after plan mode.** As soon as plan mode exits, delegate
  implementation and verification runs to subagents.
- **Request compact reports.** Ask subagents for concise summaries containing
  only findings, decisions, changed file paths, and verification evidence.
- **Parallelize independent work.** Dispatch independent subagents in parallel
  with disjoint file scopes and explicit ownership of git and validation. Queue
  dependent steps.
- **Record continuity state.** Save active orchestrator mode, all author
  models contributing to each pending change (including in-flight authors), and
  the next delegated step in the session plan or handoff.

## 3. Role and model selection

Select an available **role** first, then match **tier and work type** in
[models.md](models.md):

- **Pinned specialists:** For roles pinned in `/subagents`, omit `model` so the
  live CLI pin applies (unless the user requests an override). If a specialist
  role is unavailable, route the work to an unpinned agent with a model from
  [models.md](models.md), or suggest the matching slash command.
- **Unpinned agents:** For unpinned roles (such as `general-purpose` and
  `code-review`), pass an explicit `model` listed in [models.md](models.md) on
  every dispatch.

## 4. Review and escalation

- **Blind independent review:** For every non-trivial change, track the author
  model(s) and dispatch a **blind**, **read-only** (no file edits),
  fresh-context reviewer eligible under **Review pairing** in
  [models.md](models.md). Give it an explicit review target (commit, commit
  range, or scoped diff including new files), direct access to live files for
  context, goal-level acceptance criteria, and explicit permission to challenge
  both the deliverable and the orchestrator's framing. If a pinned review role
  fails **Review pairing** eligibility in [models.md](models.md), leave the pin
  intact and dispatch a **read-only** unpinned role with an eligible model from
  [models.md](models.md); if none is available, mark review blocked and ask the
  user.
  Frame both initial reviews and delta re-verification prompts symmetrically
  (`APPROVE` or `REQUEST_CHANGES`). Keep reviewer briefs blind to author-model
  metadata and free of checkoff lists or verdict nudges. Disclose the author
  model(s), reviewer model, and any unknown authorship, unverified independence,
  or known family overlap only in the final report and continuity notes — never
  inside the reviewer brief.
- **Second opinion:** Use the `rubber-duck` specialist as **read-only** (no
  file edits) when a design choice is costly to reverse or evidence conflicts
  (if unavailable, dispatch a **read-only** fallback per Section 3 or suggest
  `/rubber-duck`). Give it fresh context with the decision, primary evidence,
  and assumption to challenge.
- **Escalation:** When a Simple or Tier 2 attempt misses an acceptance
  criterion, escalate to `Tier 1 (default)` in [models.md](models.md); if
  `Tier 1 (default)` misses, escalate to `Tier 1 (heavy escalation)`. Include
  three items in every escalation brief:
  1. The unmet criterion.
  2. The failing test, error, or observed mismatch.
  3. What the prior attempt tried.

  Verify the returned evidence against the original criterion.

## 5. Completion check

Before reporting a step complete, confirm every item:

- You delegated every execution and verification run (any direct edit or check
  had explicit user approval for that exact action).
- Every unpinned dispatch passed a `model` listed in [models.md](models.md).
- Every brief stated acceptance/verification criteria, and every implementation
  brief stated scope/file boundaries.
- Every non-trivial change records its author model(s), fresh-context reviewer
  model, and reviewed revision in the final report and continuity notes (plus
  any unknown authorship, unverified independence, or known family overlap). The
  delivered revision
  is covered by reviewer approval (with every blocking finding resolved and any
  later change to reviewed content re-verified via fresh blind review), or each
  remaining blocker or unreviewed delta has an explicit user waiver recorded.
- Returned concrete artifacts (actual diffs, command/test outputs,
  primary-source citations) verify every acceptance criterion on the delivered
  revision.
