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

Read [models.md](models.md) immediately on invocation for execution tiers, the
judgment lane, and judgment pairing. Re-read both this file and
[models.md](models.md) before dispatching after compaction, `/model` change, or
`/resume`.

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
  with disjoint write scopes (read-only inspection and judgment may overlap) and
  explicit ownership of git and validation. Queue dependent steps.
- **Record continuity state.** Save active orchestrator mode, work-item
  review/fix round counts, loop-breaker state (whether triggered for each
  pending work item), all known author and proposer models for each pending
  change, audit, or decision (including in-flight authors), and the next
  delegated step in the session plan or handoff.

## 3. Role and model selection

Select an available **role** first, then match **execution tier** or
**judgment lane** in [models.md](models.md):

- **Pinned specialists:** For execution roles pinned in `/subagents`, omit
  `model` so the live CLI pin applies (unless the user requests an override).
  During **Execution escalation** (Section 4), track the previous effective
  execution tier from [models.md](models.md) and require a verified tier
  step-up. If the target execution pin resolves below the target tier or outside
  [models.md](models.md), leave the pin intact and dispatch an unpinned executor
  at the target tier from [models.md](models.md). If the previous pinned
  execution model is outside [models.md](models.md) (unclassified) so a tier
  step-up cannot be verified, use the no-verifiable-step-up path in Section 4
  instead of counting a nominal step-up. For judgment roles, check **Judgment
  lane** and **Judgment pairing** eligibility in [models.md](models.md) before
  applying a pin. If a specialist role is unavailable or a pin fails
  eligibility, leave the pin intact and dispatch an eligible unpinned agent
  (**read-only** for judgment roles) with an explicit `model` from
  [models.md](models.md). When no eligible unpinned dispatch is available,
  suggest the matching slash command only if its configured model meets the
  target tier in [models.md](models.md) (for execution) or **Judgment lane** and
  **Judgment pairing** eligibility in [models.md](models.md) (for judgment);
  otherwise mark the step blocked and ask the user.
- **Unpinned agents:** For unpinned roles (such as `general-purpose`, or
  unpinned `code-review`), pass an explicit `model` listed in
  [models.md](models.md) on every dispatch.

## 4. Judgment and recovery

Separate proactive **judgment** (Round 1) from reactive **recovery**. Every
judgment role below is **read-only** (no file edits), uses fresh context, and
follows Section 3 plus **Judgment lane** and **Judgment pairing** in
[models.md](models.md). Keep judgment briefs blind to source-model metadata;
disclose known source model(s), judgment model(s), and any unknown provenance,
unverified independence, or known family overlap only in the final report and
continuity notes — never inside a judgment brief. For parallel dual-family
dispatches permitted in [models.md](models.md), reconcile concrete evidence
before committing.

- **Independent review:** For every non-trivial change or standalone audit (see
  [models.md](models.md)), track any known author model(s) and dispatch a
  **blind** reviewer with an explicit review target (commit, commit range,
  scoped diff including new files, or audit scope), direct access to live files
  for context, goal-level acceptance criteria, and explicit permission to
  challenge both the deliverable and the orchestrator's framing. Frame initial
  reviews and delta re-verification prompts symmetrically (`APPROVE` or
  `REQUEST_CHANGES`), and keep review and audit prompts neutral, without
  checkoff lists or verdict nudges.
- **Adviser / challenger:** Dispatch an adviser/challenger (such as
  `rubber-duck` when eligible; otherwise an eligible **read-only** fallback per
  Section 3) for costly-to-reverse decisions, conflicting evidence, or changes
  to public contracts, persistent schemas, or security/auth boundaries. Give it
  the decision, primary evidence, and assumption to challenge.
- **Idea generator:** Dispatch an idea generator when the user requests
  alternatives, or when two or more viable approaches remain before committing
  (either extending an existing proposal or generating greenfield options). Give
  it the goal, hard invariants, and primary evidence.
- **Execution escalation:** Track the previous effective execution tier from
  [models.md](models.md). When a `Simple` or `Tier 2` attempt misses a named
  acceptance criterion, escalate to `Tier 1 (execution)` in
  [models.md](models.md). When `Tier 1 (execution)` misses, escalate to
  `Tier 1 (heavy execution escalation)`. Require a verified tier step-up per
  Section 3. When no higher-tier executor is available, or when the previous
  pinned execution model is outside [models.md](models.md) (unclassified) so a
  tier step-up cannot be verified, use the no-verifiable-step-up path (fresh
  root-cause assessment under **Loop breaker**, or Section 3 blocked fallback)
  instead of counting a nominal step-up. Include three items in every escalation
  brief:
  1. The unmet criterion.
  2. The failing test, error, or observed mismatch.
  3. What the prior attempt tried.

  Verify the returned concrete artifacts against the original criterion.
- **Loop breaker:** Count one reconciled verdict per reviewed revision (for
  example, two parallel reviewers in a permitted dual-family audit rejecting
  Round 1 count as one `REQUEST_CHANGES` round). On a second `REQUEST_CHANGES`
  round (or second failed fix attempt) for the same work item, pause blind
  fix-cycling and trigger one loop-breaker intervention: a fresh root-cause
  assessment before editing again, or a verified effective execution tier
  step-up. When a tier step-up cannot be verified (no higher-tier executor is
  available, or the previous pinned execution model is unclassified outside
  [models.md](models.md)), require a fresh root-cause assessment instead of
  counting a nominal step-up. Record the triggered loop-breaker state in
  continuity notes; the first fix following this intervention (including a
  tier-step-up fix) is the final automated attempt.
- **Hard stop:** After verifying that final automated attempt (the first fix
  following a loop-breaker intervention), if a blocker remains, recurs, or the
  work item still fails approval, stop cycling and surface the unresolved
  constraint and concrete evidence to the user. **Hard stop** takes precedence
  over further **Execution escalation** if that fix still fails.

## 5. Completion check

Before reporting a step complete, confirm every item:

- You delegated every execution and verification run (any direct edit or check
  had explicit user approval for that exact action).
- Every unpinned dispatch passed a `model` listed in [models.md](models.md), and
  every judgment dispatch and execution escalation met [models.md](models.md)
  eligibility and effective tier-step rules.
- Every brief stated acceptance/verification criteria, and every implementation
  brief stated scope/file boundaries.
- Every judgment dispatch records its known source model(s) (authors, proposers,
  or active orchestrator — or unknown provenance), fresh-context judgment
  model(s), and any unverified independence or known family overlap in the final
  report and continuity notes. Every non-trivial change also records its
  reviewed revision and has fresh blind reviewer approval (with every blocking
  finding resolved and any later change to reviewed content re-verified via
  fresh blind review), or an explicit user waiver for each remaining blocker or
  unreviewed delta.
- Returned concrete artifacts (actual diffs, command/test outputs,
  primary-source citations) verify every acceptance criterion on the delivered
  revision or audit target.
