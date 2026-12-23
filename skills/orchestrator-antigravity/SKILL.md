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

## 1. Load current routing and verify mode

Read [models.md](models.md) immediately on every invocation of this skill as
the single source of truth for lane assignment, model options, and review
pairing. Re-read both this file and [models.md](models.md) (plus
[swarm-lane.md](swarm-lane.md) if a swarm is active or planned) before
dispatching after `/compact`, `/model` change, or `/resume`.

When the active primary model is observable in context, confirm it is a
standalone model from [models.md](models.md) rather than Antigravity's built-in
`Orchestrator` preset. If built-in `Orchestrator` is active, warn the user once
— it lacks mid-run quota failover and couples `Model="inherit"` to its executor
— and recommend switching `/model` to the preferred standalone model in
[models.md](models.md).

## 2. Delegation rules

- **Delegate execution and checks by default.** Send codebase exploration,
  external web research, implementation, refactors, builds, test runs, code
  reviews, and browser/visual checks to delegated workers.
- **Limit direct work to orientation.** Restrict direct reads to brief
  orientation lookups needed to write accurate worker briefs. Edit repository
  files or run checks directly only when the user explicitly approves that exact
  action.
- **Delegate targets, primary sources, and challenge authority.** State the
  target outcome, why the work is needed, acceptance criteria, hard invariants
  (safety, security, privacy, confirmed scope, file boundaries), and pointers
  to authoritative primary sources (live files, logs, raw artifacts; flag
  superseded docs explicitly). Leave *how* to execute — design, decomposition,
  structure, phrasing, and verification strategy — to the worker's judgment
  rather than supplying step-by-step scripts, literal prose, or pre-digested
  `"verified"` claims (tag any derived context as hypothesis). Explicitly
  authorize every worker to verify premises against primary sources, stop and
  challenge flawed orchestrator targets or assumptions with evidence, and
  surface unconfirmed improvements as suggestions without expanding confirmed
  scope unilaterally.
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
  author model, any quota or enum fallbacks, and the next delegated step in
  working notes or handoffs.

## 3. Lane, role, and model selection

Match **complexity tier, work type, and quota pool** in [models.md](models.md)
first, then dispatch on its assigned **lane**:

- **`invoke_subagent` lane:** Use for work routed to `invoke_subagent` in
  [models.md](models.md) (`research` read-only sandbox, `self`, installed
  inspector agents, or transient `define_subagent` roles). This skill explicitly
  instructs you to pass an explicit `Model` option from [models.md](models.md),
  preferring exact Gemini display names whenever exposed in `invoke_subagent`'s
  `Model` enum and otherwise using the mapped fallback in [models.md](models.md).
- **`swarm` lane:** This skill explicitly instructs you to call the `swarm` tool
  whenever a task routes to the `swarm` lane in [models.md](models.md). Before
  your first `swarm` call in a session, read [swarm-lane.md](swarm-lane.md) and
  follow its protocol.
- **Current models only:** Dispatch only `Model` options (`invoke_subagent`)
  and exact model slugs (`swarm`) listed in [models.md](models.md). If
  `swarm{action:"models", all:true}` shows a listed slug is unavailable, use the
  fallback in [models.md](models.md) (or the same/next-tier available slug) and
  notify the user that `models.md` needs updating.

## 4. Review, escalation, and quota failover

- **Independent cross-family review:** For every non-trivial change, track the
  author model and dispatch a fresh-context opposite-family reviewer per
  [models.md](models.md) with direct access to live files or worktrees,
  goal-level acceptance criteria, and explicit permission to challenge both the
  deliverable and the orchestrator's framing. Keep both initial reviews and
  delta re-verification prompts symmetric (`APPROVE` or `REQUEST_CHANGES`),
  omitting `"verify items 1..N"` checkoff lists, verdict nudges, and
  author-model or quota-fallback metadata. If the author model is unknown,
  state that reviewer independence is unverified; if the opposite pool is
  exhausted, use the fallback in [models.md](models.md) and disclose
  same-family review to the user rather than in the reviewer's brief.
- **Second opinion / challenger:** When a design choice is costly to reverse or
  evidence conflicts, dispatch a fresh read-only challenger per
  [models.md](models.md) (disclosing same-family challenge explicitly if the
  opposite pool is exhausted). Pass the decision, the evidence, and the
  assumption to challenge.
- **Escalation:** When an attempt misses an acceptance criterion, step up in
  [models.md](models.md): `Simple / mechanical` → `Executor 1` / `Executor 2`
  (or `Prose & documents`) → `Tier 1 (default)` → `Tier 1 (step-up)` → `Tier 1
  (heavy escalation / deep audit)`. Include three items in every escalation
  brief:
  1. The unmet criterion.
  2. The failing test, error, or observed mismatch.
  3. What the prior attempt tried.

  Verify the returned evidence against the original criterion.
- **Quota failover:** Run the pre-flight check in [swarm-lane.md](swarm-lane.md)
  before opening or adding to `swarm`, route immediately to the fallback in
  [models.md](models.md) when the target pool is exhausted, and hot-swap
  quota-paused `swarm` workers per [swarm-lane.md](swarm-lane.md) (disclosing
  every switch).

## 5. Completion check

Before reporting a step complete, confirm every item:

- Every execution and verification run was delegated (any direct edit or check
  had explicit user approval for that exact action).
- Every `invoke_subagent` call passed an explicit `Model` option from
  [models.md](models.md), every `swarm` dispatch pinned an explicit model slug
  from [models.md](models.md), and every quota or enum fallback is disclosed.
- Every non-trivial change records its author model and fresh-context reviewer
  model (or states unverified independence / same-family quota fallback
  explicitly), and every blocking finding is resolved or explicitly accepted by
  the user.
- Every `share`/`branch` workspace edit was landed and verified before killing
  its subagent or `swarm` worker.
- Returned concrete artifacts (actual diffs, command/test outputs,
  primary-source citations) — not self-reported completion claims — verify
  every acceptance criterion.
