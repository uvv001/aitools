# Subagent and swarm model routing

Single source of truth for lane assignment, quota pools, `invoke_subagent`
tiers, and `swarm` model slugs in `orchestrator-antigravity`. Update this file
when Antigravity's model catalog or tier mappings change.

## Preferred orchestrator (primary session)

- Standalone **`gemini-4-neon-high`** by default (select directly via `/model`,
  not the built-in two-phase `Orchestrator` preset).
- Switch temporarily to `gemini-4-neon-xhigh` via `/effort xhigh` (or dispatch
  `swarm` `gemini-4-neon-xhigh`) only when deep architectural planning justifies
  the extra thinking burn. Staying on `high` keeps turns snappy and prevents
  `invoke_subagent(Model="inherit")` from silently burning `xhigh` quota on
  routine subagent work; if you do run primary on `xhigh`, route routine Tier 1
  subagents via `swarm` `gemini-4-neon-high` or drop back to `/effort high`.
- **Context limit:** Antigravity caps **Gemini 4 Neon** at **512K tokens** (vs
  1M for Gemini 4 Carbon, Gemini 4 Hydrogen, and Claude 5.5). Route >512K
  context workloads to a 1M model.

## Quota pools and effort discipline

Antigravity enforces shared 5-hour and weekly limits per pool, and **quota
drains proportionally to token cost** — higher-priced models and higher thinking
efforts consume quota faster:

- **Claude pool:** `claude-sonnet-5-5-{low,medium,high}` ($2/$10 per 1M tokens)
  and `claude-opus-5-5-{low,medium,high}` ($4/$20 per 1M). Neither exposes
  `xhigh` or `max` in Antigravity.
- **Gemini pool:** internal `flash_lite` (~$0.30/$2.50),
  `gemini-4-hydrogen-{low,medium,high,xhigh}` ($1.50/$7.50),
  `gemini-4-neon-{low,medium,high,xhigh}` ($3/$15; ~32% lower cost/task than
  Carbon at High), and `gemini-4-carbon-{low,medium,high}` ($4/$20, no `xhigh`,
  ~3x median benchmark verbosity).

Routing everyday code, prose, and reviews to Claude first while routing
exploration, mechanical checks, rapid tool loops, and failover to Gemini spreads
load across both pools.

## `invoke_subagent` tier mappings

`invoke_subagent` accepts only four `Model` enum values (not exact slugs):

| `Model` tier | Verified runtime resolution | Use for |
| --- | --- | --- |
| `flash_lite` | `gemini-3.5-flash-lite` (internal-only) | Trivial mechanical edits, formatting, log extraction, single-symbol lookups (verify output; escalate immediately to `flash` on any slip) |
| `flash` | `gemini-4-hydrogen-tiered-high` | Local `research` (no network access), external read-only web research, browser checks, Executor 2 coding/builds/tests, Gemini-pool prose/docs |
| `pro` | `gemini-4-hydrogen-tiered-xhigh` | Deeper single-pass Hydrogen reasoning only — **does not resolve to Neon or Carbon** |
| `inherit` | Primary session model + exact effort | When primary is standalone `gemini-4-neon-high`: Tier 1 default Gemini-pool work, dense grounded technical synthesis, Neon reviews, fallback challenger (for other primary models, inherits that model and effort) |

## Task-to-lane routing

Choose tier by uncertainty, risk, work type, and quota pool — not by file count
alone. Follow [swarm-lane.md](swarm-lane.md) for live quota and `swarm` slug
checks.

| Tier / Work | Lane | Primary model | Fallback / alternative |
| --- | --- | --- | --- |
| **Local codebase exploration** | `invoke_subagent` (`research`) | `Model="flash"` | `Model="flash_lite"` for trivial single-symbol lookups (`research` is sandboxed without network access) |
| **External web research** | `invoke_subagent` (`self`, read-only prompt) | `Model="flash"` | `Model="inherit"` (when primary is Neon High) or `swarm` `gemini-4-neon-high` for dense grounded synthesis (lowest fabrication rate) |
| **Browser / visual checks** | `invoke_subagent` (`self`, installed inspector agent, or `define_subagent` with `EnableMCPTools=true, EnableWriteTools=false`) | `Model="flash"` | `Model="inherit"` (when primary is Neon High) or `swarm` `gemini-4-neon-high` for nuanced visual/DOM judgment |
| **Simple / mechanical:** obvious edit or check | `invoke_subagent` (`self`) | `Model="flash_lite"` | Escalate immediately to Executor 2 (`Model="flash"`) or Executor 1, or Tier 1 if the task turns non-mechanical |
| **Executor 1 (code, Claude quota):** well-scoped to complex coding | `swarm` | `claude-sonnet-5-5-medium` (well-scoped features/edits; avoids `high` token bloat on routine edits); `claude-sonnet-5-5-high` (complex multi-file code) | Pre-flight exhausted → Executor 2 (`invoke_subagent` `Model="flash"`); mid-task exhausted → hot-swap `swarm{action:"model"}` to `gemini-4-hydrogen-high` |
| **Prose & documents:** specs, reports, skills, docs, PR/Jira write-ups | `swarm` or `invoke_subagent` (`self`) | `swarm` `claude-sonnet-5-5-medium` (natural prose, Claude pool) or `invoke_subagent` `Model="flash"` (Gemini pool fast default) | Pre-flight Claude exhausted → `invoke_subagent` `Model="flash"`; mid-task `swarm` exhausted → hot-swap to `gemini-4-hydrogen-high` (or `gemini-4-neon-high` for dense grounded technical synthesis); pair review with opposite pool |
| **Executor 2 (Gemini quota):** rapid tool loops, builds/tests, Claude fallback | `invoke_subagent` (`self`) | `Model="flash"` | `Model="pro"` (Hydrogen XHigh) for deeper single-pass reasoning; `swarm` `gemini-4-hydrogen-{low,medium,high,xhigh}` when coordinating on the board |
| **Second opinion / challenger:** costly-to-reverse choices or conflicting evidence | `swarm` (read-only prompt, omit `fork`) | Opposite family from primary: `claude-sonnet-5-5-high` or `claude-opus-5-5-medium` (Gemini primary); `gemini-4-neon-high` or `gemini-4-neon-xhigh` (Claude primary) | Pre-flight exhausted → define read-only role via `define_subagent(EnableWriteTools=false)` and dispatch via `invoke_subagent(Model="inherit")` when `inherit` is in an available pool (else `Model="flash"` / `"pro"`); mid-task `swarm` exhausted → hot-swap to `gemini-4-neon-high` (Claude exhausted) or `claude-sonnet-5-5-high` (Gemini exhausted) |
| **Tier 1 (default):** uncertain approach, interacting constraints, costly failure, or standard independent review | `invoke_subagent` (`self`) or `swarm` | `invoke_subagent` `Model="inherit"` (when primary is standalone Neon High) or `swarm` `gemini-4-neon-high` / `claude-sonnet-5-5-high` | Cross-pool failover between `claude-sonnet-5-5-high` and `gemini-4-neon-high`; pick the opposite family from the author for reviews |
| **Tier 1 (step-up):** default Tier 1 misses the bar, or systemic multi-file refactoring | `swarm` | `gemini-4-neon-xhigh` (Gemini pool) or `claude-opus-5-5-medium` (Claude pool; Anthropic default effort, strong systemic refactoring) | Cross-pool failover between `gemini-4-neon-xhigh` and `claude-opus-5-5-medium` |
| **Tier 1 (heavy escalation / deep audit):** step-up fails, >512K deep audit, security/cybersecurity, or adversarial verification | `swarm` | `claude-opus-5-5-high` (deep multi-turn debugging, critical architecture/security) or `gemini-4-carbon-high` (exhaustive long-horizon exploration, cybersecurity, adversarial verification — highest Gemini quota burn) | Cross-pool failover between `claude-opus-5-5-high` and `gemini-4-carbon-high` |

## Independent review pairing

Start every independent reviewer in a **fresh context** (omit `fork` on `swarm`
reviewers):

- **Claude-authored change** (`claude-sonnet-5-5-*` / `claude-opus-5-5-*`):
  review with **Gemini 4 Neon** (`invoke_subagent` `Model="inherit"` when
  primary is standalone `gemini-4-neon-high`, or `swarm` `gemini-4-neon-high` /
  `gemini-4-neon-xhigh`), or `gemini-4-carbon-high` for exhaustive security or
  adversarial audits.
- **Gemini-authored change** (`flash_lite` / `flash` / `pro` / `gemini-4-*`):
  review with **Claude Sonnet 5.5** (`swarm` `claude-sonnet-5-5-high`) or
  **Claude Opus 5.5** (`swarm` `claude-opus-5-5-medium` for systemic changes,
  `claude-opus-5-5-high` for deep security/architecture audits).
- **Cross-pool exhaustion fallback:** if the opposite pool has zero quota and no
  AI credits cover it, review with a stronger distinct tier in the available
  pool (for example `gemini-4-neon-high`/`xhigh` reviewing Hydrogen, or
  `claude-opus-5-5-medium` reviewing Sonnet) and state same-family review due to
  quota explicitly (or unverified independence if no distinct tier is
  available).
