# Subagent model routing

Authoritative model assignments and review pairing for `orchestrator-ghcopilot`.

## Unpinned task tiers

Choose the tier by uncertainty and risk, even for single-file edits.

| Tier / Work | Preferred model |
| --- | --- |
| **Simple:** mechanical code or text change with an obvious check (format conversions, targeted single-line patches) | `mai-code-2-flash` |
| **Tier 2 (code):** medium-to-high complexity code change with a known approach | `mai-code-2` (default). Alternatives: `gpt-6.1-terra` (low-step refactors), `gemini-helium` (rapid tool loops). |
| **Tier 2 (prose & documents):** specifications, reports, review documents, Jira/PR descriptions, skills, and documentation | `gemini-helium` |
| **Tier 1 (default):** uncertain approach, interacting constraints, costly failure, or independent review | `gpt-6.2-sol`, or `gemini-4-neon` (flat 1M context; prefer above 272K tokens). |
| **Tier 1 (heavy escalation):** only when default Tier 1 misses an acceptance criterion, or for deep security and architecture audits | `gpt-6.3-astra` or `gemini-4-carbon`. |

## Review pairing

For `code-review` or Tier 1 review, choose a Tier 1 model outside all known
author families (use Tier 1 default unless heavy escalation applies). Relax
family exclusion only when no outside Tier 1 family exists. Independently of
eligibility, disclose unknown authorship, unverified independence, or known
family overlap to the user only.

- **Gemini author** (`gemini-4-*`, `gemini-helium`): `gpt-6.2-sol` (heavy: `gpt-6.3-astra`).
- **OpenAI author** (`gpt-*`): `gemini-4-neon` (heavy: `gemini-4-carbon`).
- **Other author** (such as `mai-code-2*`): `gpt-6.2-sol` or `gemini-4-neon` (heavy: `gpt-6.3-astra` or `gemini-4-carbon`).
