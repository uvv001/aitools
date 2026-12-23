# Failure, pin-conflict, and dirty-checkout recovery

Disclosed recovery rules for `orchestrator-ghcopilot`.

## Definitions and state

- **`verified step-up`:** An escalation from a classified tier in `models.md` to a strictly higher tier (`Simple` or `Tier 2` -> `Tier 1 (execution)`; `Tier 1 (execution)` -> `Tier 1 (heavy execution escalation)`). An unclassified prior execution model (a model outside `models.md` or unknown, from either a pin or an explicitly approved direct edit) provides no **verified step-up**.
- **`final attempt`:** The single automated fix allowed for a work item after a **Loop breaker** intervention (including a tier-step-up fix). State transitions: `not-triggered` (initial state before **Loop breaker**) -> `pending` (when **Loop breaker** triggers) -> `consumed` (when that fix dispatches).
- **Root-cause assessment:** A fresh-context, read-only diagnosis dispatched to either a `Judgment lane` challenger (per `models.md` pairing with a **blind brief**) or a fresh-context `Tier 1 (execution)` read-only agent.
- **Round counting:** Count each failed delivery attempt on a work item once. Combine all unmet acceptance criteria and any reconciled `REQUEST_CHANGES` verdict for that attempt into one failure (two parallel dual-family reviewers rejecting the same revision count as one `REQUEST_CHANGES` verdict). When one attempt both misses an acceptance criterion and returns `REQUEST_CHANGES`, treat it as a missed-criterion failure.
- **Continuity persistence:** Record the current `final attempt` state (`not-triggered`, `pending`, or `consumed`), work-item round counts, and **provenance** in continuity notes whenever recovery fires.

## Recovery decision table

| Trigger | Action | Remaining attempts | Terminal state |
| --- | --- | --- | --- |
| 1st failed attempt: missed criterion (with or without `REQUEST_CHANGES`), **verified step-up** available | Escalate via **verified step-up** with the 3-item escalation brief | 1 before Loop breaker | Continue |
| 1st failed attempt: `REQUEST_CHANGES` only (all criteria met), classified prior tier | Dispatch a targeted fix at the current classified tier with the 3-item escalation brief | 1 before Loop breaker | Continue |
| 1st failed attempt: missed criterion (with or without `REQUEST_CHANGES`) with no **verified step-up**, or `REQUEST_CHANGES` only on an unclassified prior execution model | Trigger **Loop breaker** and set `final attempt = pending`. Run a **root-cause assessment**, then dispatch the `final attempt`. Set `final attempt = consumed` when that fix dispatches | 1 (`final attempt`) | Continue |
| 2nd failed attempt on the same work item (`final attempt = not-triggered`) | Trigger **Loop breaker** and set `final attempt = pending`. If a **verified step-up** is available, dispatch it as the `final attempt`. Otherwise, run a **root-cause assessment**, then dispatch the `final attempt`. Set `final attempt = consumed` when that fix dispatches | 1 (`final attempt`) | Continue |
| After `final attempt = consumed`: the fix misses a criterion, fails review, or any blocker remains or recurs | Trigger **Hard stop** (takes precedence over further escalation) | 0 | **Hard stop:** report unmet gate, unresolved constraint, and concrete evidence to user |
| Review returns findings without an explicit `APPROVE` or `REQUEST_CHANGES` verdict | Run one fresh, read-only verdict clarification (using `models.md` pairing and a **blind brief**) without consuming an implementation attempt. If still inconclusive, stop and report the missing verdict | Unchanged | Continue; **Blocked:** ask user if still inconclusive |
| `required` `/subagents` pin fails the task's `models.md` assignment or Judgment eligibility, and another available eligible agent exists | Leave the pin intact and dispatch another available eligible agent using `SKILL.md` Step 2 dispatch rules | Unchanged | Continue |
| No eligible dispatch exists (including when `general-purpose` and any other fallback agent are absent or locked by an incompatible `required` pin) | Stop dispatching and report the unmet routing or pairing gate | 0 | **Blocked:** ask user |

**Hard stop** and **Blocked** stops exit the workflow directly and report the unmet gate and concrete evidence instead of running `Completion check`.

## 3-item escalation brief

Include all three items in every escalation or post-failure fix brief:

1. The unmet criterion or blocking review finding.
2. The failing test, error, or observed mismatch.
3. What the prior attempt tried.

Verify returned concrete artifacts against the original criterion, and re-run fresh blind review when the review gate applies.

## Interrupted dirty work

When the user takes over, narrows scope, or stops active work on a shared checkout:

- Stop active subagents immediately.
- Inspect in-flight edits against the pre-edit dirty state before resuming or handing off, and flag out-of-scope edits.
- Keep edits with unclear ownership and ask the user before reverting them.
