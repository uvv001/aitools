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
- **Limit direct work to orientation.** Restrict direct reads to short
  orientation lookups needed to write accurate subagent briefs. Edit repository
  files or run checks directly only when the user explicitly approves that exact
  action.
- **Write outcome-driven briefs.** Define the target, why the work is needed,
  acceptance criteria, and hard constraints (such as approved design decisions
  and file scopes). Let the subagent decide how to reach the target within those
  bounds.
- **Resume delegating after plan mode.** As soon as plan mode exits, delegate
  implementation and verification runs to subagents.
- **Request compact reports.** Ask subagents for concise summaries containing
  only findings, decisions, changed file paths, and verification evidence.
- **Parallelize independent work.** Dispatch independent subagents in parallel
  with disjoint file scopes and explicit ownership of git and validation. Queue
  dependent steps.
- **Record continuity state.** Save active orchestrator mode, the in-flight
  author model, and the next delegated step in the session plan or handoff.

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

- **Independent review:** For every non-trivial change, track the author model
  and dispatch a cross-family reviewer per [models.md](models.md). If the author
  model is unknown, state that reviewer independence is unverified.
- **Second opinion:** Use the `rubber-duck` specialist when a design choice is
  costly to reverse or evidence conflicts (if unavailable, follow Section 3 or
  suggest `/rubber-duck`). Pass the decision, the evidence, and the assumption
  to challenge.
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
- Every non-trivial change records its author model and cross-family reviewer
  model (or states that independence is unverified), and every blocking finding
  is resolved or explicitly accepted by the user.
- Subagent evidence satisfies every acceptance criterion.
