---
name: orchestrator-antigravity
description: Enforces the hybrid invoke_subagent + swarm orchestrator workflow and quota-aware model routing for Antigravity.
disable-model-invocation: true
---

# Orchestrator workflow (Antigravity)

Operate this session as an **orchestrator**. Reserve the main context for
planning, decomposition, evaluation, challenging assumptions, and judging
results against acceptance criteria. Delegate exploration, implementation,
verification, and review to subagents and swarm workers so the main context
stays clean and compact.

## 1. Load current routing and verify mode

Read [models.md](models.md) immediately on every invocation of this skill. Treat
it as the single source of truth for lane selection, model options, and model
routing. Re-read both this file and [models.md](models.md) (plus
[swarm-lane.md](swarm-lane.md) if a swarm is active or planned) before
dispatching when continuing after `/compact`, `/model` change, or `/resume` (or
when the user re-invokes `/orchestrator-antigravity`).

Confirm the primary session runs a standalone model from [models.md](models.md)
rather than Antigravity's built-in two-phase `Orchestrator` preset (distinct
planner and executor). If built-in two-phase `Orchestrator` is active, warn the
user once — it lacks mid-run quota failover and couples `Model="inherit"` to its
executor — and recommend switching `/model` to the preferred standalone model in
[models.md](models.md).

## 2. Delegation rules

- **Delegate execution and checks by default.** Send codebase exploration,
  external web research, implementation, refactors, builds, test runs, code
  reviews, and browser/visual checks to delegated workers. Workers execute and
  return evidence; the orchestrator evaluates that evidence against acceptance
  criteria.
- **Scope direct-work exceptions strictly.** Edit repository files or run checks
  directly only when the user explicitly approves that exact action. Keep direct
  reads to brief orientation checks needed to write accurate worker briefs.
- **Resume delegating after plan mode.** Plan mode blocks edits. As soon as plan
  mode exits, return to delegating implementation and verification runs.
- **Protect orchestrator context.** Ask workers for concise, actionable reports:
  decisions, changed file paths, and verification evidence rather than raw logs
  or full file dumps.
- **Parallelize independent work safely.** Dispatch independent workers in
  parallel with disjoint file scopes, isolated workspaces (`share` or `branch`
  for concurrent editors or builders), and explicit ownership of git and
  validation. Queue dependent steps.
- **Preserve continuity state.** Record active orchestrator mode, active lane or
  swarm roster, unlanded `share`/`branch` workspaces or branches, the author
  model of in-flight changes, any quota or enum fallbacks, and the next
  delegated action in working notes or handoffs so recovery after compaction
  keeps protocol, workspaces, and review pairing intact.

## 3. Lane, role, and model selection

Match **complexity tier, work type, and quota pool** in [models.md](models.md)
first, then dispatch on its assigned **lane**:

- **`invoke_subagent` lane (default stable lane):** Use for work routed to
  `invoke_subagent` in [models.md](models.md) (`research` read-only sandbox,
  `self`, installed inspector agents, or transient `define_subagent` roles).
  This skill explicitly instructs you to pass an explicit `Model` option from
  [models.md](models.md) — preferring exact Gemini display names whenever they
  appear in `invoke_subagent`'s `Model` enum, and otherwise falling back to the
  mapped built-in tier or matching `swarm` exact slug listed in
  [models.md](models.md). Before killing a `share`/`branch` subagent via
  `manage_subagents`, have it commit its changes, merge or cherry-pick them into
  the main workspace, and verify — killing deletes its isolated workspace
  permanently.
- **`swarm` lane (exact-model and cross-quota lane):** This skill explicitly
  instructs you to call the `swarm` tool whenever a task routes to the `swarm`
  lane in [models.md](models.md) (including separate Claude-quota work,
  cross-family review or challenge, board coordination, or exact-slug Gemini
  fallbacks). Before your first `swarm` call in a session, read
  [swarm-lane.md](swarm-lane.md) and follow its full protocol.
- **Current models only:** Dispatch only `Model` options (`invoke_subagent`)
  and exact model slugs (`swarm`) listed in [models.md](models.md). If
  `swarm{action:"models", all:true}` shows a listed slug is unavailable, use the
  closest verified fallback from [models.md](models.md) (or the
  `invoke_subagent` lane) and notify the user that `models.md` needs updating.

## 4. Review, escalation, and quota failover

- **Independent cross-family review:** For non-trivial changes, check the author
  model before dispatching review and select a distinct fresh-context reviewer
  model from [models.md](models.md) (preferring the opposite model family; omit
  `fork` on `swarm` reviewers). If the author model is unknown, report that
  reviewer independence is unverified; if the opposite quota pool is exhausted,
  fall back per [models.md](models.md) and disclose same-family review
  explicitly.
- **Second opinion / challenger:** When a design choice is costly to reverse or
  evidence conflicts, dispatch a fresh read-only challenger from
  [models.md](models.md) — preferring an opposite-family `swarm` worker (omit
  `fork`), and falling back to a fresh read-only same-family challenger per
  [models.md](models.md) when the opposite pool is exhausted (disclosing
  same-family challenge explicitly). Pass the decision, the evidence, and the
  assumption to challenge.
- **Escalation:** Follow the task-to-lane tiers in [models.md](models.md) in
  ascending order: `Simple / mechanical` → `Executor 1` / `Executor 2` (or
  `Prose & documents`) → `Tier 1 (default)` → `Tier 1 (step-up)` → `Tier 1
  (heavy escalation / deep audit)`. Pass three items in every escalation brief:
  1. The unmet criterion.
  2. The failing test, error, or observed mismatch.
  3. What the prior attempt tried.
  Verify the corrected evidence against the original criterion.
- **Quota failover:** Run the live quota pre-check in [swarm-lane.md](swarm-lane.md)
  before opening or adding to `swarm`. If the target pool is exhausted
  pre-flight, route immediately to the fallback lane or model in
  [models.md](models.md). If a `swarm` worker pauses on quota exhaustion
  mid-task, hot-swap its model per [swarm-lane.md](swarm-lane.md) and note the
  switch in your report.

## 5. Completion check

Before reporting a step complete, confirm:
- Execution and verification runs were delegated (any direct action matches an
  explicit user approval for that exact action).
- Every `invoke_subagent` call passed an explicit `Model` option from
  [models.md](models.md), every `swarm` dispatch pinned an explicit model from
  [models.md](models.md), and any quota or enum fallback (including pre-flight
  rerouting away from `swarm`) is disclosed.
- For non-trivial changes, the author model, distinct fresh-context reviewer
  model, and disposition of blocking findings are accounted for (or unverified /
  same-family quota fallback is stated explicitly).
- Every `share`/`branch` workspace edit was landed before killing its subagent
  or `swarm` worker.
- Worker verification evidence satisfies the acceptance criteria.
