# Subagent and swarm model routing

Single source of truth for lane assignment, quota pools, `invoke_subagent`
model options, and `swarm` model slugs in `orchestrator-antigravity`. Update
this file when Antigravity's model catalog or tier mappings change.

## Preferred orchestrator (primary session)

- Standalone **`gemini-4-neon-high`** by default (select directly via `/model`,
  not the built-in two-phase `Orchestrator` preset).
- Switch temporarily to `gemini-4-neon-xhigh` via `/effort xhigh` (or dispatch
  `invoke_subagent` `Model="Gemini Neon (XHigh)"` / `swarm`
  `gemini-4-neon-xhigh`) only when deep architectural planning justifies the
  extra thinking burn. Staying on `high` keeps turns snappy and prevents
  `invoke_subagent(Model="inherit")` from silently burning `xhigh` quota on
  routine subagent work; if you do run primary on `xhigh`, route routine Tier 1
  subagents via `invoke_subagent(Model="Gemini Neon (High)")` (when exposed),
  `swarm` `gemini-4-neon-high`, or drop back to `/effort high`.
- **Context limit:** Antigravity caps **Gemini 4 Neon** and **Gemini Helium**
  at **512K tokens** (vs 1M for Gemini 4 Carbon and Claude 5.5). Route >512K
  context workloads to a 1M model (`claude-sonnet-5-5-*` for everyday
  code/prose; `claude-opus-5-5-*` or `gemini-4-carbon-high` for deep audits).

## Quota pools and effort discipline

Antigravity enforces shared 5-hour and weekly limits per pool, and **quota
drains proportionally to token cost** — higher-priced models and higher thinking
efforts consume quota faster:

- **Claude pool:** `claude-sonnet-5-5-{low,medium,high}` ($2/$10 per 1M tokens)
  and `claude-opus-5-5-{low,medium,high}` ($4/$20 per 1M). Neither exposes
  `xhigh` or `max` in Antigravity.
- **Gemini pool:** internal `flash_lite` (~$0.30/$2.50),
  `gemini-helium-{low,medium,high,xhigh}` ($1.50/$7.50; replaces Hydrogen with
  >40% fewer output tokens and tighter execution discipline),
  `gemini-4-neon-{low,medium,high,xhigh}` ($3/$15; ~32% lower cost/task than
  Carbon at High), and `gemini-4-carbon-{low,medium,high}` ($4/$20, no `xhigh`,
  ~3x median benchmark verbosity).

Routing everyday code, prose, and reviews to Claude first while routing
exploration, mechanical checks, rapid tool loops, and failover to Gemini spreads
load across both pools.

## `invoke_subagent` model options and tier mappings

`invoke_subagent` always accepts four built-in `Model` tiers (`flash_lite`,
`flash`, `pro`, `inherit`). On personal Google Accounts with a Gemini primary
model (`agy v1.6.2+`), its `Model` enum also accepts exact Gemini picker display
names (such as `"Gemini Helium (High)"`, `"Gemini Neon (High)"`,
`"Gemini Neon (XHigh)"`, `"Gemini Carbon (High)"`), which map 1:1 to their `agy
models` slugs (`gemini-helium-high`, `gemini-4-neon-high`, etc.). Claude models
remain `swarm`-only.

When exact Gemini display names are exposed in `invoke_subagent`, prefer them
over legacy `flash`; when unavailable, use the fallback listed below (built-in
tier when one exists, otherwise the matching `swarm` exact slug):

| `Model` option | Runtime resolution | If unexposed in `invoke_subagent` | Use for |
| --- | --- | --- | --- |
| `flash_lite` | `gemini-3.5-flash-lite` (internal-only) | Built-in (always available) | Trivial mechanical edits, formatting, log extraction, single-symbol lookups (verify output; escalate immediately to Helium/`flash` on any slip) |
| `Gemini Helium (High)` | `gemini-helium-high` | `Model="flash"` (legacy Hydrogen High) | Preferred fast Gemini default: local `research` (no network access), external read-only web research, browser checks, Executor 2 coding/builds/tests, Gemini-pool prose/docs |
| `flash` | `gemini-4-hydrogen-tiered-high` | Built-in (always available) | Legacy fallback for Helium High work only when exact Gemini display names are unavailable |
| `Gemini Helium (XHigh)` / `pro` | `gemini-helium-xhigh` / `gemini-helium-tiered-xhigh` | `Model="pro"` (always available) | Deeper single-pass Helium reasoning only — **`pro` does not resolve to Neon or Carbon** |
| `Gemini Neon (High)` / `inherit` | `gemini-4-neon-high` / primary model + exact effort | `Model="inherit"` (if primary is Neon High) or `swarm` `gemini-4-neon-high` | Tier 1 default Gemini-pool work, dense grounded technical synthesis, Neon reviews, fallback challenger (`inherit` copies primary effort, so use `"Gemini Neon (High)"` or `swarm` `gemini-4-neon-high` when primary runs `xhigh`) |
| `Gemini Neon (XHigh)` / `Gemini Carbon (High)` | `gemini-4-neon-xhigh` / `gemini-4-carbon-high` | `swarm` `gemini-4-neon-xhigh` / `gemini-4-carbon-high` | Gemini-pool Tier 1 step-up (`Neon XHigh`) or heavy audit (`Carbon High`) on `invoke_subagent` when board coordination is unneeded |

## Task-to-lane routing

Choose tier by uncertainty, risk, work type, and quota pool — not by file count
alone. When exact Gemini display names are unavailable in `invoke_subagent`,
apply the fallback column above. Follow [swarm-lane.md](swarm-lane.md) for live
quota and `swarm` slug checks.

| Tier / Work | Lane | Primary model | Fallback / alternative |
| --- | --- | --- | --- |
| **Local codebase exploration** | `invoke_subagent` (`research`) | `Model="Gemini Helium (High)"` | `Model="flash_lite"` for trivial single-symbol lookups (`research` is sandboxed without network access) |
| **External web research** | `invoke_subagent` (`self`, read-only prompt) | `Model="Gemini Helium (High)"` | `Model="Gemini Neon (High)"`, `Model="inherit"` (when primary is Neon High), or `swarm` `gemini-4-neon-high` for dense grounded synthesis (lowest fabrication rate) |
| **Browser / visual checks** | `invoke_subagent` (`self`, installed inspector agent, or `define_subagent` with `EnableMCPTools=true, EnableWriteTools=false`) | `Model="Gemini Helium (High)"` | `Model="Gemini Neon (High)"`, `Model="inherit"` (when primary is Neon High), or `swarm` `gemini-4-neon-high` for nuanced visual/DOM judgment |
| **Simple / mechanical:** obvious edit or check | `invoke_subagent` (`self`) | `Model="flash_lite"` | Escalate immediately to Executor 2 (`Model="Gemini Helium (High)"`), Executor 1, or Tier 1 if the task turns non-mechanical |
| **Executor 1 (code, Claude quota):** well-scoped to complex coding | `swarm` | `claude-sonnet-5-5-medium` (well-scoped features/edits; avoids `high` token bloat on routine edits); `claude-sonnet-5-5-high` (complex multi-file code) | Pre-flight exhausted → Executor 2 (`invoke_subagent` `Model="Gemini Helium (High)"`); mid-task exhausted → hot-swap `swarm{action:"model"}` to `gemini-helium-high` |
| **Prose & documents:** specs, reports, skills, docs, PR/Jira write-ups | `swarm` or `invoke_subagent` (`self`) | `swarm` `claude-sonnet-5-5-medium` (natural prose, Claude pool) or `invoke_subagent` `Model="Gemini Helium (High)"` (Gemini pool fast default) | Pre-flight Claude exhausted → `invoke_subagent` `Model="Gemini Helium (High)"`; mid-task `swarm` exhausted → hot-swap to `gemini-helium-high` (or `gemini-4-neon-high` for dense grounded technical synthesis); pair review with opposite pool |
| **Executor 2 (Gemini quota):** rapid tool loops, builds/tests, Claude fallback | `invoke_subagent` (`self`) | `Model="Gemini Helium (High)"` | `Model="Gemini Helium (XHigh)"` or `Model="pro"` (Helium XHigh) for deeper single-pass reasoning; `swarm` `gemini-helium-{low,medium,high,xhigh}` when coordinating on the board |
| **Second opinion / challenger:** costly-to-reverse choices or conflicting evidence | `swarm` (read-only prompt, omit `fork`) | Opposite family from primary: `claude-sonnet-5-5-high` or `claude-opus-5-5-medium` (Gemini primary); `gemini-4-neon-high` or `gemini-4-neon-xhigh` (Claude primary) | Pre-flight opposite pool exhausted (disclose same-family challenge): Gemini primary (Claude exhausted) → `define_subagent(EnableWriteTools=false)` via `invoke_subagent` `Model="Gemini Neon (High)"` / `"inherit"` (else `"Gemini Helium (XHigh)"` / `"pro"` / `"flash"`); Claude primary (Gemini exhausted) → `define_subagent(EnableWriteTools=false)` via `invoke_subagent` `Model="inherit"` or a fresh read-only `swarm` Claude worker; mid-task `swarm` exhausted → hot-swap to `gemini-4-neon-high` (Claude exhausted) or `claude-sonnet-5-5-high` (Gemini exhausted) |
| **Tier 1 (default):** uncertain approach, interacting constraints, costly failure, or standard independent review | `invoke_subagent` (`self`) or `swarm` | `invoke_subagent` `Model="Gemini Neon (High)"` (or `Model="inherit"` when primary is standalone Neon High), or `swarm` `gemini-4-neon-high` / `claude-sonnet-5-5-high` | Cross-pool failover between `claude-sonnet-5-5-high` and `gemini-4-neon-high`; pick the opposite family from the author for reviews |
| **Tier 1 (step-up):** default Tier 1 misses the bar, or systemic multi-file refactoring | `swarm` or `invoke_subagent` (`self`) | `swarm` `gemini-4-neon-xhigh` / `invoke_subagent` `Model="Gemini Neon (XHigh)"` (Gemini pool) or `swarm` `claude-opus-5-5-medium` (Claude pool; Anthropic default effort, strong systemic refactoring) | Cross-pool failover between `gemini-4-neon-xhigh` and `claude-opus-5-5-medium` |
| **Tier 1 (heavy escalation / deep audit):** step-up fails, >512K deep audit, security/cybersecurity, or adversarial verification | `swarm` or `invoke_subagent` (`self`) | `swarm` `claude-opus-5-5-high` (deep multi-turn debugging, critical architecture/security) or `swarm` `gemini-4-carbon-high` / `invoke_subagent` `Model="Gemini Carbon (High)"` (exhaustive long-horizon exploration, >512K Gemini audits, cybersecurity, adversarial verification — highest Gemini quota burn) | Cross-pool failover between `claude-opus-5-5-high` and `gemini-4-carbon-high` |

## Independent review pairing

Start every independent reviewer in a **fresh context** (omit `fork` on `swarm`
reviewers):

- **Claude-authored change** (`claude-sonnet-5-5-*` / `claude-opus-5-5-*`):
  review with **Gemini 4 Neon** (`invoke_subagent` `Model="Gemini Neon (High)"`
  or `Model="inherit"` when primary is standalone `gemini-4-neon-high`, or
  `swarm` `gemini-4-neon-high` / `gemini-4-neon-xhigh`), or
  `gemini-4-carbon-high` (`swarm` or `invoke_subagent`
  `Model="Gemini Carbon (High)"`) for exhaustive security or adversarial audits.
- **Gemini-authored change** (`flash_lite` / `flash` / `pro` / `"Gemini *"` /
  `gemini-helium-*` / `gemini-4-*`): review with **Claude Sonnet 5.5** (`swarm`
  `claude-sonnet-5-5-high`) or **Claude Opus 5.5** (`swarm`
  `claude-opus-5-5-medium` for systemic changes, `claude-opus-5-5-high` for deep
  security/architecture audits).
- **Cross-pool exhaustion fallback:** if the opposite pool has zero quota and no
  AI credits cover it, review with a stronger distinct tier in the available
  pool (for example `gemini-4-neon-high`/`xhigh` reviewing Helium, or
  `claude-opus-5-5-medium` reviewing Sonnet) and state same-family review due to
  quota explicitly (or unverified independence if no distinct tier is
  available).
