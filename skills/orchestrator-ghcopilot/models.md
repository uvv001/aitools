# Subagent model routing

Authoritative model assignments and judgment pairing for `orchestrator-ghcopilot`.

## Execution tiers

Choose the tier by uncertainty and risk, even for single-file edits.

| Tier / Work | Preferred model |
| --- | --- |
| **Simple:** mechanical code or text change with an obvious check (format conversions, targeted single-line patches) | `mai-code-2-flash` |
| **Tier 2 (code):** medium-to-high complexity code change with a known approach | `mai-code-2` (default). Alternatives: `gpt-6.1-terra` (low-step refactors), `gemini-helium` (rapid tool loops). |
| **Tier 2 (prose & documents):** specifications, reports, review documents, Jira/PR descriptions, skills, and documentation | `gemini-helium` |
| **Tier 1 (execution):** uncertain approach, interacting constraints, or costly failure | `gpt-6.2-sol`, or `gemini-4-neon` (flat 1M context; prefer above 272K tokens). |
| **Tier 1 (heavy execution escalation):** when Tier 1 (execution) misses an acceptance criterion, or for deep security and architecture debugging | `gpt-6.3-astra` or `gemini-4-carbon`. |

## Judgment lane

Use `gpt-6.3-astra` or `gemini-4-carbon` from Round 1 for three read-only roles:

1. **Independent review:** blind review of non-trivial changes, or standalone audits (such as security or architecture).
2. **Adviser / challenger:** costly-to-reverse decisions, conflicting evidence, or changes to public contracts, persistent schemas, or security/auth boundaries.
3. **Idea generator:** when the user requests alternatives, or when two or more viable approaches remain before committing.

Default to one cross-family model per dispatch. Run `gpt-6.3-astra` and
`gemini-4-carbon` in parallel only for high-consequence audits (such as security
or architecture) and for greenfield idea divergence; reconcile concrete evidence
before committing. Apply **Judgment pairing** below to both single-model and
parallel dual-family dispatches.

## Judgment pairing

Apply this rule to every judgment role (review, adviser/challenger, and idea
generator). Define the **source** family to exclude for each role:

- **Independent review:** all known contributing author models (for non-trivial
  changes and standalone audits).
- **Adviser / challenger:** the proposer (including the orchestrator when it
  originated the decision).
- **Idea generator:** the originating model when extending a proposal; for
  greenfield idea generation, the orchestrator's active model (treat an unknown
  orchestrator model as unknown provenance).

For a single-model dispatch, choose a Judgment lane model outside all known
source families. When source identity is unknown (such as unknown codebase or
artifact authorship, or an unknown orchestrator model), treat any known
contributors as source; if no source family is known, any Judgment lane model
is eligible.

In a permitted parallel dual-family dispatch — high-consequence audits (such as
security or architecture) or greenfield idea divergence — a model outside all
known source families satisfies independence, and the second model adds a
supplementary perspective. Relax family exclusion only when no outside Judgment
lane family exists, or for the supplementary model of a permitted parallel
dual-family dispatch. Independently of eligibility, disclose unknown provenance,
unverified independence, or any known family overlap (including when a
supplementary model or both models in a parallel dispatch overlap a known
source) to the user only — never inside a judgment brief.

- **Gemini source** (`gemini-4-*`, `gemini-helium`): `gpt-6.3-astra`.
- **OpenAI source** (`gpt-*`): `gemini-4-carbon`.
- **Other source** (neither Gemini nor OpenAI, such as `mai-code-2*`):
  `gpt-6.3-astra` or `gemini-4-carbon`.

Evaluate **Judgment pairing** eligibility before `/subagents` specialist pin
preference. A judgment role pinned in `/subagents` (such as `code-review` or
`rubber-duck`) is eligible only when its pinned model satisfies **Judgment
lane** and **Judgment pairing**. When the pin is eligible, omit `model` so the
pin applies. When the pin fails eligibility, leave the pin intact and dispatch a
**read-only** unpinned role with an eligible model from this section. If no
eligible unpinned dispatch is available, suggest a matching slash command only
when its configured model is eligible; otherwise mark the judgment step blocked
and ask the user.
