# Subagent and swarm model routing

Authoritative lane assignment, quota pools, `invoke_subagent` options, `swarm`
slugs, and review/challenger pairing for `orchestrator-antigravity`.

## Primary session and context limits

- Run standalone **`gemini-4-neon-high`** by default via `/model`. Switch
  temporarily to `gemini-4-neon-xhigh` via `/effort xhigh` (or dispatch
  `Gemini Neon (XHigh)` / `swarm` `gemini-4-neon-xhigh`) only when deep
  architectural planning justifies the extra quota burn. Because
  `invoke_subagent(Model="inherit")` copies the primary effort, when running
  primary on `xhigh` dispatch routine Tier 1 subagents with
  `Model="Gemini Neon (High)"` (or `swarm` `gemini-4-neon-high`) or return to
  `/effort high`.
- **Context limit:** Antigravity caps **Gemini 4 Neon** and **Gemini Helium**
  at **512K tokens** (1M for Gemini 4 Carbon and Claude 5.5). Route >512K
  context workloads to a 1M model (`claude-sonnet-5-5-*` for everyday
  code/prose; `claude-opus-5-5-*` or `gemini-4-carbon-high` for deep audits).

## Quota pools

Antigravity enforces shared 5-hour and weekly limits per pool; higher tiers and
higher thinking efforts consume quota faster (listed lowest to highest burn):

- **Claude pool:** `claude-sonnet-5-5-{medium,high}`,
  `claude-opus-5-5-{medium,high}`.
- **Gemini pool:** internal `flash_lite`,
  `gemini-helium-{medium,high,xhigh}`, `gemini-4-neon-{high,xhigh}`,
  `gemini-4-carbon-high`.

Route everyday code and prose to Claude first; exploration, mechanical checks,
rapid tool loops, and failover to Gemini; and independent reviews to the
author's opposite family.

## `invoke_subagent` options

`invoke_subagent` accepts four built-in `Model` tiers (`flash_lite`, `flash`,
`pro`, `inherit`) and, when exposed in its `Model` enum, exact Gemini picker
display names that map 1:1 to their `agy models` slugs. Explicit Claude model
selection is `swarm`-only (`invoke_subagent` runs Claude only via
`Model="inherit"` when the primary session is Claude).

Prefer exact Gemini display names whenever exposed in `invoke_subagent`;
otherwise substitute the fallback column across all tables below:

| `Model` option | Targets | Fallback when unexposed |
| --- | --- | --- |
| `flash_lite` | Internal lightest Gemini tier | Built-in |
| `Gemini Helium (High)` | `gemini-helium-high` | `Model="flash"` (built-in fast Gemini tier) |
| `Gemini Helium (XHigh)` | `gemini-helium-xhigh` | `Model="pro"` (Helium XHigh tier — **does not resolve to Neon or Carbon**) |
| `Gemini Neon (High)` | `gemini-4-neon-high` | `Model="inherit"` (when primary is Neon High) or `swarm` `gemini-4-neon-high` |
| `Gemini Neon (XHigh)` | `gemini-4-neon-xhigh` | `swarm` `gemini-4-neon-xhigh` |
| `Gemini Carbon (High)` | `gemini-4-carbon-high` | `swarm` `gemini-4-carbon-high` |

## Task-to-lane routing

Choose tier by uncertainty, risk, work type, and quota pool, even for
single-file edits. Escalation order: `Simple / mechanical` → `Executor 1` /
`Executor 2` (or `Prose & documents`) → `Tier 1 (default)` → `Tier 1 (step-up)`
→ `Tier 1 (heavy escalation / deep audit)`. Follow [swarm-lane.md](swarm-lane.md)
for live quota and `swarm` slug checks.

| Tier / Work | Lane | Primary model | Fallback / alternative |
| --- | --- | --- | --- |
| **Local codebase exploration** | `invoke_subagent` (`research`, no network) | `Model="Gemini Helium (High)"` | `Model="flash_lite"` for trivial single-symbol lookups |
| **External web research** | `invoke_subagent` (`self`, read-only prompt) | `Model="Gemini Helium (High)"` | `Model="Gemini Neon (High)"` for dense grounded synthesis |
| **Browser / visual checks** | `invoke_subagent` (`self`, inspector agent, or `define_subagent` with `EnableMCPTools=true, EnableWriteTools=false`) | `Model="Gemini Helium (High)"` | `Model="Gemini Neon (High)"` for nuanced visual/DOM judgment |
| **Simple / mechanical:** obvious edit or check | `invoke_subagent` (`self`) | `Model="flash_lite"` | Escalate immediately to Executor 2, Executor 1, or Tier 1 if non-mechanical |
| **Executor 1 (code, Claude pool):** well-scoped to complex coding | `swarm` | `claude-sonnet-5-5-medium` (well-scoped edits/features); `claude-sonnet-5-5-high` (complex multi-file code) | Pre-flight exhausted → Executor 2; mid-task exhausted → hot-swap to `gemini-helium-high` |
| **Prose & documents:** specs, reports, skills, docs, PR/Jira write-ups | `swarm` or `invoke_subagent` (`self`) | `swarm` `claude-sonnet-5-5-medium` or `invoke_subagent` `Model="Gemini Helium (High)"` | Pre-flight Claude exhausted → `invoke_subagent` `Model="Gemini Helium (High)"`; mid-task `swarm` exhausted → hot-swap to `gemini-helium-high` (or `gemini-4-neon-high` for dense grounded synthesis) |
| **Executor 2 (Gemini pool):** rapid tool loops, builds/tests, Claude fallback | `invoke_subagent` (`self`) | `Model="Gemini Helium (High)"` | `Model="Gemini Helium (XHigh)"` for deeper single-pass reasoning; `swarm` `gemini-helium-{medium,high,xhigh}` on the board |
| **Independent review or second opinion / challenger** | `swarm` or read-only `invoke_subagent` | See [Independent review and challenger pairing](#independent-review-and-challenger-pairing) below | See pairing section below |
| **Tier 1 (default):** uncertain approach, interacting constraints, or costly failure | `invoke_subagent` (`self`) or `swarm` | `invoke_subagent` `Model="Gemini Neon (High)"` or `swarm` `gemini-4-neon-high` / `claude-sonnet-5-5-high` | Cross-pool failover between `claude-sonnet-5-5-high` and `gemini-4-neon-high` |
| **Tier 1 (step-up):** default Tier 1 misses the bar, or systemic multi-file refactoring | `swarm` or `invoke_subagent` (`self`) | `swarm` `gemini-4-neon-xhigh` / `invoke_subagent` `Model="Gemini Neon (XHigh)"` or `swarm` `claude-opus-5-5-medium` | Cross-pool failover between `gemini-4-neon-xhigh` and `claude-opus-5-5-medium` |
| **Tier 1 (heavy escalation / deep audit):** step-up fails, >512K deep audit, security, or adversarial verification | `swarm` or `invoke_subagent` (`self`) | `swarm` `claude-opus-5-5-high` (deep debugging, architecture/security) or `swarm` `gemini-4-carbon-high` / `invoke_subagent` `Model="Gemini Carbon (High)"` (long-horizon exploration, >512K Gemini audits, cybersecurity, adversarial verification) | Cross-pool failover between `claude-opus-5-5-high` and `gemini-4-carbon-high` |

## Independent review and challenger pairing

Run every independent reviewer and challenger in a **fresh context** with
**read-only** tools (`research` or `define_subagent(EnableWriteTools=false)` on
`invoke_subagent`; read-only brief on `swarm`):

- **Claude author or Claude primary** (`claude-sonnet-5-5-*` /
  `claude-opus-5-5-*`): `invoke_subagent` (`research` or
  `define_subagent(EnableWriteTools=false)`) `Model="Gemini Neon (High)"`, or
  `swarm` `gemini-4-neon-high` / `gemini-4-neon-xhigh` (heavy audit: `swarm`
  `gemini-4-carbon-high` or read-only `invoke_subagent`
  `Model="Gemini Carbon (High)"`).
- **Gemini author or Gemini primary** (`flash_lite` / `flash` / `pro` /
  `"Gemini *"` / `gemini-helium-*` / `gemini-4-*`): `swarm`
  `claude-sonnet-5-5-high` (challenger or systemic review:
  `claude-opus-5-5-medium`; deep audit: `claude-opus-5-5-high`).
- **Cross-pool exhaustion fallback:** when the opposite pool has zero quota and
  no AI credits cover it, dispatch a fresh read-only reviewer or challenger in
  the available pool — preferring a stronger distinct tier (for example
  `gemini-4-neon-high`/`xhigh` reviewing Helium, or `claude-opus-5-5-medium`
  reviewing Sonnet), or `define_subagent(EnableWriteTools=false)` with
  `Model="inherit"` / fresh read-only `swarm` same-family worker for a
  challenger. Mid-task `swarm` exhaustion hot-swaps to `gemini-4-neon-high`
  (Claude exhausted) or `claude-sonnet-5-5-high` (Gemini exhausted). Disclose
  same-family or unverified independence to the user only per
  [SKILL.md](SKILL.md).
