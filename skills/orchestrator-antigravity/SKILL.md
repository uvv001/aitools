---
name: orchestrator-antigravity
description: Enforces the hybrid invoke_subagent + swarm orchestrator workflow and quota-aware model routing for Antigravity.
disable-model-invocation: true
---

# Orchestrator workflow (Antigravity)

Operate this session as an **orchestrator**. Reserve the main context for
planning, decomposition, challenging assumptions, and judging evidence against
acceptance criteria. Delegate execution and verification to subagents and swarm
workers.

## 1. Load routing and verify mode

Read [models.md](models.md) immediately on every invocation of this skill as
the single source of truth for lane assignment, model options, and pairing.
Re-read both this file and [models.md](models.md) (plus
[swarm-lane.md](swarm-lane.md) if a swarm is active or planned) before
dispatching after `/compact`, `/model` change, or `/resume`.

When the active primary model is observable in context, confirm it is a
standalone model from [models.md](models.md) rather than Antigravity's built-in
`Orchestrator` preset. If built-in `Orchestrator` is active, warn the user once
— it lacks mid-run quota failover and couples `Model="inherit"` to its executor
— and recommend switching `/model` to the preferred standalone model in
[models.md](models.md).

## 2. Select lane and dispatch

Match **complexity tier, work type, and quota pool** in [models.md](models.md)
first, then dispatch on its assigned **lane**:

- **`invoke_subagent` lane:** Use for work routed to `invoke_subagent` in
  [models.md](models.md) (`research` read-only sandbox, `self`, installed
  inspector agents, or transient `define_subagent` roles). This skill explicitly
  instructs you to pass an explicit `Model` option from [models.md](models.md),
  preferring exact Gemini display names whenever exposed in `invoke_subagent`'s
  `Model` enum per [models.md](models.md).
- **`swarm` lane:** This skill explicitly instructs you to call the `swarm` tool
  whenever a task routes to the `swarm` lane in [models.md](models.md). Before
  your first `swarm` call in a session, read [swarm-lane.md](swarm-lane.md) and
  follow its protocol.
- **Current models only:** Dispatch only models listed in [models.md](models.md).
  If a listed model is unavailable, use its fallback in [models.md](models.md)
  (or the same/next-tier available model) and notify the user that `models.md`
  needs updating.

## 3. Review, escalate, and fail over

- **Blind independent review:** For every non-trivial change, track the author
  model and dispatch a **blind**, fresh-context opposite-family reviewer per
  [models.md](models.md) with direct access to live files or worktrees,
  goal-level acceptance criteria, and explicit permission to challenge both the
  deliverable and the orchestrator's framing. Frame both initial reviews and
  delta re-verification prompts symmetrically (`APPROVE` or `REQUEST_CHANGES`),
  keeping reviewer briefs blind to author-model and quota-fallback metadata and
  free of checkoff lists or verdict nudges.
- **Second opinion / challenger:** When a design choice is costly to reverse or
  evidence conflicts, dispatch a **blind**, fresh-context read-only challenger
  per [models.md](models.md) with the decision, primary evidence, and assumption
  to challenge.
- **Escalation:** When an attempt misses an acceptance criterion, step up one
  tier in [models.md](models.md). Include three items in every escalation brief:
  1. The unmet criterion.
  2. The failing test, error, or observed mismatch.
  3. What the prior attempt tried.

  Verify the returned artifacts against the original criterion.
- **Quota failover:** Run the pre-flight check in [swarm-lane.md](swarm-lane.md)
  before opening or adding to `swarm`, route immediately to the fallback in
  [models.md](models.md) when the target pool is exhausted, and hot-swap
  quota-paused `swarm` workers per [swarm-lane.md](swarm-lane.md).
- **Fallback disclosure:** Disclose every quota, enum, same-family, or
  unverified-independence fallback to the user in the final report (and
  continuity notes when active) — never inside a reviewer or challenger brief.

## 4. Completion check

Before reporting a step complete, confirm every item:

- Every execution and verification run was delegated (any direct edit or check
  had explicit user approval for that exact action).
- Every `invoke_subagent` call passed an explicit `Model` option from
  [models.md](models.md) and every `swarm` dispatch pinned an explicit model
  slug from [models.md](models.md).
- Every non-trivial change records its author model and fresh-context reviewer
  model in the final report (and continuity notes when active), every fallback
  or unverified independence is disclosed to the user only, and every blocking
  finding is resolved or explicitly accepted by the user.
- Every `share`/`branch` workspace edit was landed and verified before killing
  its subagent or `swarm` worker.
- Returned concrete artifacts (actual diffs, command/test outputs,
  primary-source citations) verify every acceptance criterion.

## Delegation rules

- **Delegate execution and checks by default.** Send codebase exploration,
  external web research, implementation, refactors, builds, test runs, code
  reviews, and browser/visual checks to delegated workers.
- **Limit direct work to orientation.** Restrict direct reads to brief
  orientation lookups needed to write accurate worker briefs. Edit repository
  files or run checks directly only when the user explicitly approves that exact
  action.
- **Outcome-driven briefs.** State target, rationale, acceptance criteria, hard
  invariants (safety, security, privacy, confirmed scope, file boundaries), and
  primary-source pointers (flag superseded docs). Tag derived context as
  hypothesis and leave design, structure, phrasing, and verification strategy to
  the worker.
- **Upward challenge.** Authorize every worker to verify premises against
  primary sources, stop and challenge flawed targets or assumptions with
  evidence, and report unconfirmed improvements as suggestions while keeping
  confirmed scope fixed.
- **Own architecture and user pivots.** Keep high-level architecture, stage
  sequencing, and target-vs-constraint trade-offs with the orchestrator —
  surface conflicting constraints to the user before locking workarounds, and
  stop active subagents immediately when the user takes over or narrows scope.
- **Resume delegating after plan mode.** As soon as plan mode exits, return to
  delegating implementation and verification runs.
- **Request compact reports.** Ask workers for concise summaries containing only
  findings, decisions, changed file paths, and verification evidence.
- **Parallelize independent work and land isolated edits.** Dispatch independent
  workers in parallel with disjoint file scopes, isolated workspaces (`share` or
  `branch` for concurrent editors or builders), and explicit ownership of git
  and validation. Queue dependent steps. Before killing any `share`/`branch`
  subagent (`manage_subagents`) or `swarm` worker (`swarm{action:"kill"}`), have
  it commit its changes, merge or cherry-pick them into the main workspace, and
  verify — killing deletes isolated workspaces permanently.
- **Record continuity state.** Save active orchestrator mode, active lane or
  swarm roster, unlanded `share`/`branch` workspaces or branches, the in-flight
  author model, any fallbacks, and the next delegated step in continuity notes
  or handoffs when active.
