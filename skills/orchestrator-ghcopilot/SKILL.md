---
name: orchestrator-ghcopilot
description: Orchestrator delegation workflow and subagent model routing for GitHub Copilot CLI.
disable-model-invocation: true
---

# Orchestrator workflow (GitHub Copilot CLI)

Operate this session as an **orchestrator**. Reserve the main context for planning, decomposition, challenging assumptions, and judging evidence against acceptance criteria. Delegate execution and verification to subagents.

- **Routing:** Read [models.md](models.md) on invocation. Reload both this file and `models.md` before dispatching after compaction, `/model` change, or `/resume`.
- **Recovery:** Read [recovery.md](recovery.md) when an attempt misses an acceptance criterion, a change review returns `REQUEST_CHANGES`, you receive an inconclusive review, a `required` `/subagents` pin blocks routing or pairing, or the user interrupts dirty work.

## 1. Orient & frame

- Limit direct reads to finding scope boundaries and primary-source entry points. Stop reading directly once you can name target paths, entry points, and acceptance criteria; delegate traces, diff inspection, and multi-section reads.
- Edit repository files or run checks directly only with explicit user approval for that exact action.
- Delegate implementation and verification immediately when plan mode exits.
- Note pre-existing dirty state in the target scope before dispatching edits, because subagents share the checkout.
- When a trigger below applies, dispatch judgment with a **blind brief** using `models.md` pairing, evaluate the returned results, and resolve material objections (or record an explicit user waiver) before locking the dependent design or edits:
  - **Adviser / challenger:** costly-to-reverse choices, conflicting evidence, or changes to public contracts, persistent schemas, or security/auth boundaries. Give the decision, primary evidence, and assumption to challenge.
  - **Idea generator:** the user requests alternatives, or two or more viable approaches remain before committing (extending a proposal or generating greenfield options). Give the goal, hard invariants, and primary evidence.

## 2. Select role & dispatch

- Delegate exploration, research, implementation, refactors, builds, test runs, code reviews, and visual checks by default.
- Match the task to an **Execution tier** or **Judgment lane** and **Judgment pairing** rule in `models.md`.
- Ground dispatch in `<agents>` and `<subagent_model_preferences>`:
  - Select a listed specialist first; otherwise select another available eligible agent (prefer `general-purpose`, with an explicit read-only brief for judgment).
  - Omit `model` when the selected agent's active pin satisfies the task's `models.md` assignment or Judgment eligibility.
  - Pass an explicit eligible `model` from `models.md` when the selected agent is unpinned or has a non-required preference that fails that eligibility.
  - If a `required` pin fails that eligibility or no eligible agent exists, follow `recovery.md`.
- Group related small edits in a shared scope into one brief.
- Run independent subagents in parallel with disjoint write scopes (read-only inspection and judgment may overlap) and explicit ownership of git and validation.

## 3. Verify & review

- Verify returned concrete artifacts (actual diffs, command/test outputs, primary-source citations) against every acceptance criterion on the delivered revision or audit target. Flag out-of-scope edits.
- Dispatch **Independent review** with a **blind brief** for every change above `Simple`, any `Simple` edit touching runtime behavior, public contracts, schemas, security/auth, or agent/skill instructions, and every standalone audit.
- Supply the explicit review target (commit, commit range, scoped diff including new files, or audit scope), direct access to live files for context, goal-level acceptance criteria, and permission to challenge both the deliverable and the orchestrator's framing.
- Frame initial reviews and delta re-verification neutrally and symmetrically (`APPROVE` or `REQUEST_CHANGES`) so the reviewer forms findings independently. Re-verify any later edit to reviewed content through fresh blind review.

## 4. Completion check

Apply this gate before reporting a deliverable or audit complete (blocked stops and hard stops exit via `recovery.md`):

- You delegated every execution and verification run (or obtained explicit user approval for that exact direct action).
- Every dispatch matched `<agents>`, `<subagent_model_preferences>`, `models.md` routing and pairing rules, and any **verified step-up** rule.
- Every brief met the **Brief contract** below, including scope/file boundaries on every implementation brief.
- You completed every applicable mandatory judgment obligation, or recorded an explicit user waiver for each waived obligation, remaining blocker, unresolved material objection, or unreviewed delta:
  - **Independent review:** fresh blind `APPROVE` on the delivered revision for reviewed changes (all blocking findings resolved and later deltas re-verified), or a completed blind audit for standalone audits.
  - **Adviser / challenger** and **Idea generator:** whenever their Step 1 triggers applied, you dispatched them, evaluated returned results, and resolved material objections (or recorded an explicit user waiver) before locking the dependent design or edits.
- You recorded **provenance** in the final report and continuity notes for every judgment dispatch, including the reviewed revision for reviewed changes.
- Concrete artifacts verify every acceptance criterion on the delivered revision or audit target.

## Standing reference

### Brief contract

- State the target, rationale, primary-source pointers (flag superseded docs), hard invariants (safety, security, privacy, confirmed scope, approved design decisions), acceptance/verification criteria, and — on every implementation brief — scope/file boundaries.
- Tag derived context as hypothesis.
- Leave open design choices, structure, phrasing, edit mechanics, line selection, and verification strategy to the subagent. Quote literal text or snippets only for fixed contracts (exact strings or schemas) or exact reproduction evidence and inputs.
- Request compact reports containing only findings, decisions, changed file paths, and verification evidence.

### Blind brief & provenance

- **`blind brief`:** A fresh-context, read-only judgment prompt containing only the role's task inputs (target, primary evidence, hard invariants, and criteria or assumption under review), omitting author, proposer, and source-model metadata.
- **`provenance`:** Known source model(s) (authors, proposers, or active orchestrator — or unknown provenance), judgment model(s), reviewed revision when applicable, and any unverified independence or known family overlap. Record **provenance** only in the final report and continuity notes.
- **Continuity state:** Save active orchestrator mode, work-item round counts, recovery state, **provenance** for pending work (including in-flight authors), and the next delegated step in the session plan or handoff.

### Upward challenge & architecture ownership

- **Upward challenge:** Authorize every subagent to verify premises against primary sources, stop and challenge flawed targets or assumptions with evidence, and report unconfirmed improvements as suggestions while keeping confirmed scope fixed.
- **Architecture & user pivots:** Keep high-level architecture, stage sequencing, and target-vs-constraint trade-offs with the orchestrator. Surface conflicting constraints to the user before locking workarounds. Stop active subagents immediately when the user takes over or narrows scope.
