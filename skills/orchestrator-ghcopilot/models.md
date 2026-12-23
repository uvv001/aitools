# Subagent model routing

## Execution tiers

Choose the tier by uncertainty and risk across all delegated work, even for single-file edits.

| Tier / Work | Preferred model |
| --- | --- |
| **Simple:** routine build/test checks, or mechanical code/text edits with an obvious check (format conversions, targeted single-line patches) | `mai-code-2-flash` |
| **Tier 2 (code):** medium-to-high complexity code changes with a known approach | `mai-code-2` (default); `gpt-6.1-terra` (low-step refactors); `gemini-helium` (rapid tool loops) |
| **Tier 2 (prose & documents):** specifications, reports, review documents, Jira/PR descriptions, skills, and documentation | `gemini-helium` |
| **Tier 2 (exploration, research & UI inspection):** codebase exploration, external research, and UI inspection | `gpt-6.1-terra` (codebase exploration); `gemini-helium` (external research, UI inspection) |
| **Tier 1 (execution):** uncertain approach, interacting constraints, or costly failure | `gpt-6.2-sol`, or `gemini-4-neon` (prefer above 272K tokens) |
| **Tier 1 (heavy execution escalation):** Tier 1 (execution) escalation, or deep security and architecture debugging | `gpt-6.3-astra` or `gemini-4-carbon` |

## Judgment lane and pairing

- **Lane models:** `gpt-6.3-astra` and `gemini-4-carbon` (read-only from Round 1 for **Independent review**, **Adviser / challenger**, and **Idea generator**).
- **Dispatch count:** Default to one cross-family model per dispatch. Run both models in parallel only for high-consequence audits (such as security or architecture) and greenfield idea divergence; reconcile concrete evidence before committing.

### Source family by role

- **Independent review:** all known contributing author models.
- **Adviser / challenger:** the proposer (including the active orchestrator when it originated the decision).
- **Idea generator:** the originating model when extending a proposal, or the active orchestrator for greenfield divergence (treat an unknown orchestrator model as unknown provenance).

### Pairing rules

- Exclude all known source families on single-model dispatches. When provenance is partial, exclude all known contributors.
- On permitted parallel dual-family dispatches, a model outside all known source families satisfies independence, and the second model adds a supplementary perspective.
- Relax family exclusion only when no outside Judgment lane family exists, or for that supplementary model.
- **Gemini source** (`gemini-4-*`, `gemini-helium`): `gpt-6.3-astra`.
- **OpenAI source** (`gpt-*`): `gemini-4-carbon`.
- **Other source** (such as `mai-code-2*`) or no known source family: `gpt-6.3-astra` or `gemini-4-carbon`.
- **Both Gemini and OpenAI sources:** select the Judgment lane model opposite the latest revision's author (or latest proposer; pick either model when that source is outside both families or unknown), and disclose prior-round overlap in **provenance**.
