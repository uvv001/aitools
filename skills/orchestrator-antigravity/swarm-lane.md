# Swarm lane protocol

Operational reference for exact-model delegation via the `swarm` tool. Read this
before your first `swarm` call in a session. Model names and fallbacks live in
[models.md](models.md).

## 1. Pre-flight quota check

Before opening the `swarm` lane or adding a worker on a separate-quota or Tier 1
model, inspect live availability:

- In Antigravity CLI (`v1.5.22+`), run `agy usage` (or `agy usage --json`) for a
  zero-token check of both pools before deciding whether to open `swarm`.
- Across all surfaces (Antigravity App and CLI), call
  `swarm{action:"models", all:true}` before your first `swarm{action:"add"}` to
  verify exact accepted model names, live `quota_remaining` / `quota_resets`,
  and `quota_note` (whether AI credits cover overages).
- If the target pool is exhausted and uncovered by credits, route immediately to
  the fallback lane/model in [models.md](models.md) without calling `add`, and
  disclose the quota-driven fallback.

## 2. Lean roster, sharding, `fork`, and brief hygiene

- **Name the swarm once** (`swarm{action:"title", title:"<short goal>"}`) when
  opening the lane.
- **Spawn only task workers** named for their job (`impl-auth`, `review-auth`).
  Omit `narrator` and `monitor` unless the user explicitly asks for them.
- **Shard parallel slices cleanly:** Pass `tasks:[...]` (or `n`) on
  `swarm{action:"add"}` to fan out homogeneous work across `<name>-1`..`<name>-<k>`,
  paired with `workspace:"share"` or `"branch"` whenever concurrent workers edit
  or build.
- **Keep reviewers fresh; scope `fork` strictly:** Pass `fork:"<member>"` (or
  `"coordinator"`) only for warm-context continuations or sub-investigations
  that genuinely need prior history. Start every independent reviewer and
  challenger fresh (omit `fork`) so author context never biases verification.
- **Pin `model` explicitly** on every `swarm{action:"add"}` call using an exact
  model slug from [models.md](models.md) verified in Section 1.
- **Write self-contained, secret-free briefs.** Workers start with a clean
  context (unless forked) and every brief is public on the shared board. State
  exact file scope, non-goals, verification commands, and completion format:
  instruct the worker to post `@coordinator [done] <concise summary, changed
  paths, verification evidence>` (or `@coordinator [blocked] <cause>`).
- **Enforce read-only roles in the brief.** `swarm` workers have full tools; for
  reviewers and challengers, instruct read-only analysis with zero file edits or
  mutating commands.

## 3. Board turn lifecycle and waiting

- **One-turn board-tool arrival:** `post_message`, `read_board`, and
  `swarm_wait` appear on the turn *after* your first `swarm{action:"add"}`. On
  the startup turn, add the needed worker(s) with complete briefs and end the
  turn cleanly.
- **Wait passively, reference by `#seq`:** Use `swarm_wait{since:<last_seq>}`
  rather than polling `read_board` in a loop. Refer to earlier posts by sequence
  number (`#4`) instead of copy-pasting worker output across posts.
- **Target `@mentions` tightly:** Mention only the member that must act next
  (`@impl-auth`). Reserve `@all` for shared decisions affecting every worker.

## 4. Mid-run quota failover (hot-swap)

When a worker hits quota exhaustion, it pauses and **does not auto-resume** when
quota refreshes (it stays paused until its model is switched, a new board post
mentions it, or you message it directly):

1. Check `swarm{action:"status"}` and wait until the worker is `waiting` (wait
   for a `working` turn to finish before switching).
2. Keep the worker alive — **never `kill` and re-`add` for quota exhaustion**.
   Call `swarm{action:"model", name:"<worker>", model:"<fallback from models.md>"}`
   so it retains its full conversation history and resumes where it stopped.
3. Inform the user which model ran out and which fallback model took over, and
   record the switch in continuity notes.

## 5. Workspaces, landing, and teardown

- **Isolate concurrent writers:** Pass `workspace:"share"` (or `"branch"` for a
  full clone) whenever multiple workers edit or build concurrently. Keep
  single-writer workers and all read-only reviewers on `workspace:"inherit"`.
- **Land before killing:** `swarm{action:"kill"}` is permanent and **deletes**
  any `share` or `branch` workspace. Have the worker commit its work, then
  merge or cherry-pick those commits into the main workspace and verify before
  calling `kill`.
- **Reuse or retire cleanly:** `waiting` workers cost zero tokens and can handle
  review fixes via `@<worker>`. Once a worker's task is verified and landed (and
  no follow-up is expected), kill it so future board posts do not leak into
  unrelated work.
